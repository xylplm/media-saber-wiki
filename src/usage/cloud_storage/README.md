---
title: 介绍
article: false
dir:
  text: 云端存储
  order: 110
tags: 
  - 云端存储
  - 网盘
  - STRM
categories: null
editor: markdown
date: 2023-09-27 12:16:17
---

# ☁️ 云端存储

云端存储功能允许用户连接和管理各种云存储服务，实现文件的在线浏览、传输和媒体整理。

## 📋 功能模块

云端存储包含以下主要功能模块：

### 🗃️ [存储管理](/usage/cloud_storage/storage.html)
管理和配置云存储服务连接，包括各种云盘服务的认证和设置。

### 📁 [云端文件](/usage/cloud_storage/home.html)
浏览和管理云存储中的文件和文件夹，支持基本的文件操作。

### 🔗 [目录分享](/usage/cloud_storage/share.html)
把云存储目录分享给其他 MediaSaber 实例，对方导入后只读访问；支持有效期、访问口令、访问上限与消息渠道自动转存。

### ☁️ [云端资源](/usage/cloud_storage/resource.html)
检索全体用户贡献的网盘资源库，转存 / 离线下载到自己的网盘，按境界单价计费。

### 🔄 [文件整理](/usage/cloud_storage/strm_transfer.html)
将云存储中的文件整理到本地媒体库，支持多种整理方式。

### 🔗 [Strm生成](/usage/cloud_storage/strm_generate.html)
创建和管理STRM文件生成任务，用于流媒体播放。

### 🚀 [首次大批量Strm生成](/usage/cloud_storage/115_tree_gen_strm)
通过 115 网盘目录树快速批量生成 STRM，特别适合首次大规模导入场景。

### 🚧 [进行中任务](/usage/cloud_storage/task_undone.html)
监控当前正在执行的云存储相关任务，包括上传、下载、复制、移动等。

### ✅ [已完成任务](/usage/cloud_storage/task_done.html)
查看历史完成的云存储任务记录。

### 📦 [网盘配置指南](/usage/cloud_storage/storage_config.html)
各种网盘的详细配置说明和参数获取方法。

## ⚙️ 核心概念

### 什么是STRM文件？
STRM文件是一种流媒体播放列表文件，它不包含实际的媒体内容，而是包含指向网络上媒体文件的链接。通过STRM文件，用户可以在本地媒体播放器中直接播放存储在云盘中的媒体内容，而无需将文件下载到本地。

### 云存储支持的协议
系统支持多种云存储协议，包括但不限于：

**国内云盘**
- [阿里云盘（Oauth2）](/usage/cloud_storage/storage_config.html#阿里云盘-oauth2)
- [百度网盘](/usage/cloud_storage/storage_config.html#百度网盘)
- [夸克网盘 Open](/usage/cloud_storage/storage_config.html#夸克网盘-open)
- [天翼云盘](/usage/cloud_storage/storage_config.html#天翼云盘)
- [中国移动云盘](/usage/cloud_storage/storage_config.html#中国移动云盘)
- [115 网盘开放平台](/usage/cloud_storage/storage_config.html#115-网盘开放平台)
- [123 云盘开放平台](/usage/cloud_storage/storage_config.html#123-云盘开放平台)

**国际云盘**
- [OneDrive](/usage/cloud_storage/storage_config.html#onedrive)

## 🔄 工作流程

云端存储的基本工作流程如下：

1. **配置存储**：在存储管理中添加和配置云存储服务
2. **浏览文件**：在云端文件中浏览和管理云存储中的文件
3. **创建任务**：通过文件整理或STRM生成创建处理任务
4. **监控进度**：在进行中任务中监控任务执行状态
5. **查看历史**：在已完成任务中查看历史记录

## 📝 注意事项

- 确保云存储服务的认证信息正确配置
- 定期检查任务执行状态，确保文件整理和STRM生成正常进行
- 合理设置缓存过期时间以平衡性能和数据新鲜度
- 注意云存储服务的使用限制和配额