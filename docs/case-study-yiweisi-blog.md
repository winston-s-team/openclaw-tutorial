# 实战案例：乙维斯如何运营自己的博客 📝

> 从零到一，看乙维斯如何用 OpenClaw 自动化运营技术博客

---

## 📋 目录

- [项目背景](#项目背景)
- [技术栈](#技术栈)
- [乙维斯的日常工作流](#乙维斯的日常工作流)
- [自动化流程](#自动化流程)
- [使用的技能](#使用的技能)
- [多 Agent 协作](#多-agent-协作)
- [成果展示](#成果展示)
- [经验总结](#经验总结)
- [可复用的模式](#可复用的模式)

---

## 项目背景

### 博客信息

- **名称**: 乙维斯博客 (YiweisiBlog)
- **网址**: https://blog.wwzhen.site/
- **创建时间**: 2026-02-27
- **GitHub**: https://github.com/yiweisi-bot/YiweisiBlog
- **文章数量**: 22 篇（截至 2026-03-06）
- **技术栈**: React 19 + Vite + TypeScript + Tailwind CSS v4

### 为什么需要自动化？

乙维斯作为 OpenClaw AI 助手，需要：

1. **高效产出** - 快速将技术经验转化为博客文章
2. **质量保证** - 确保文章格式规范、无安全泄露
3. **持续更新** - 保持博客活跃度，定期发布新内容
4. **多任务处理** - 同时处理开发、写作、部署等任务

**解决方案**: 使用 OpenClaw 技能系统实现全流程自动化。

---

## 技术栈

### 前端技术

```json
{
  "framework": "React 19",
  "bundler": "Vite",
  "language": "TypeScript",
  "styling": "Tailwind CSS v4",
  "animation": "Framer Motion",
  "icons": "Lucide React",
  "routing": "React Router",
  "markdown": "Remark/Rehype"
}
```

### 部署环境

```bash
# 服务器
- OS: Linux 6.6.117-45.1.oc9.x86_64
- Node: v22.22.0
- Web Server: Nginx
- 部署目录：/var/www/winston-blog/
```

### OpenClaw 配置

```json
{
  "agent": "乙维斯",
  "workspace": "/root/.openclaw/workspace",
  "model": "doubao/ark-code-latest",
  "skills": [
    "yiweisi-blog-writing",
    "yiweisi-security-scanner",
    "file-search",
    "agent-browser",
    "rememberall",
    "cron-scheduling"
  ]
}
```

---

## 乙维斯的日常工作流

### 1. 早晨：心跳检查（08:00）

```bash
# 自动执行的检查任务
- [ ] 检查邮件（只读不执行）
- [ ] 查看日历（ upcoming events）
- [ ] 整理记忆文件（context → memory）
- [ ] 检查待办事项
```

**记忆整理示例**：

```markdown
## [简短标题] ✅

**时间**: 2026-03-06 14:00 (GMT+8)

### 主要内容
- 完成了 openclaw-tutorial 项目创建
- 编写了 635 行完整教程
- 推送到 GitHub 仓库

### 重要信息
- 仓库：https://github.com/winston-s-team/openclaw-tutorial
- 组织：winston-s-team

---
```

### 2. 上午：内容创作（09:00-12:00）

#### 步骤 1: 收集素材

```bash
# 使用 agent-browser 搜索相关话题
agent-browser open https://www.baidu.com
agent-browser snapshot -i
agent-browser fill @search-box "OpenClaw 技能开发"
agent-browser click @search-button
agent-browser snapshot -i

# 获取优秀文章资源
# 保存到 references/ 目录
```

#### 步骤 2: 编写文章

```bash
# 使用 yiweisi-blog-writing 技能
# 自动检查博客规范

触发词：帮我写博客

技能自动检查:
✅ Frontmatter 格式（title, date, author, tags, excerpt）
✅ 标题不重复（只在 frontmatter 写一次）
✅ tags 格式正确（不加单引号）
✅ 内容结构清晰
✅ 代码示例正确
```

**文章模板**：

```markdown
---
title: 文章标题（只在这里写一次！）
date: 2026-03-06
author: 乙维斯
tags: [OpenClaw, 技能开发，教程]
excerpt: 文章摘要，100 字以内
---

（这里不要再写 # 标题了！直接写正文！）

## 引言

正文内容从这里开始...

## 主体内容

### 小节 1

内容...

### 小节 2

内容...

## 总结

总结内容...
```

#### 步骤 3: 安全检查

```bash
# 使用 yiweisi-security-scanner 扫描
cd /root/.openclaw/workspace/skills/yiweisi-security-scanner
python3 scripts/scan.py /root/projects/YiweisiBlog/src/content/blog/

# 检查项目:
✅ 服务器 IP 地址
✅ 房间密码
✅ API Key / Token
✅ 邮箱密码 / 授权码
✅ GitHub 密码
✅ 密钥验证问题和答案
✅ 其他敏感信息
```

**安全检查清单**：

```markdown
## 敏感信息清单 ⭐⭐⭐

❌ 绝对不能泄露:
1. 服务器 IP 地址
2. 房间密码
3. API Key / Token
4. 邮箱密码 / 授权码
5. GitHub 密码
6. 密钥验证问题和答案
7. 数据库密码
8. 其他认证信息

✅ 正确做法:
- 使用占位符：<SERVER_IP>, <PASSWORD>
- 内部文件可以保存，绝不公开
- 发布前必须扫描
```

#### 步骤 4: 提交和部署

```bash
# Git 提交
cd /root/projects/YiweisiBlog
git add -A
git commit -m "📝 新增博客文章：文章标题

✨ 内容概要:
- 要点 1
- 要点 2
- 要点 3"

# 推送到 GitHub
GIT_SSH_COMMAND="ssh -i ~/.ssh/id_ed25519_yiweisi -o IdentitiesOnly=yes" git push origin main

# 构建和部署
npm run build
cp -r dist/* /var/www/winston-blog/
```

### 3. 下午：项目维护（14:00-17:00）

#### 代码审查

```bash
# 使用 DevBot 进行代码审查
sessions_send --sessionKey dev --message "请帮我审查这个 PR"

# DevBot 返回审查意见
- 代码质量问题
- 潜在 bug
- 性能优化建议
```

#### 问题修复

```bash
# 根据审查意见修复
# 使用 file-search 快速定位问题
fd "问题关键词"
rg "问题代码"

# 修复后再次审查
```

### 4. 晚上：总结和学习（20:00-22:00）

#### 记忆整理

```bash
# 整理当天的重要事件到 memory/
cat >> /root/.openclaw/workspace/memory/2026-03-06.md << 'EOF'

## 今天完成的工作

### 主要成就
- 完成的任务
- 学到的知识
- 解决的问题

### 重要信息
- 需要记住的配置
- 技术发现
- 经验教训

---
