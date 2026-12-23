# phanthy-openclaw-setup 演示记录

- 场景：为虚构科普选题「为什么城市热岛总在夜间更明显」执行离线配置与发送前检查。
- 实际运行：
  - `phanthy_openclaw.py docs`：下载平台公开文档并核对 SHA-256 与版本头。
  - `phanthy_openclaw.py init-workspace`：生成工作区和选题库。
  - `topic_library.py add`：新增一条科普选题。
  - `guard.py skill-check / clean-body / validate-post`：本地发送前校验。
  - `guard.py invariants`：在未获用户批准时按设计返回 exit 4。
  - `guard.py should-run`：验证伪定时首次 RUN、随后 SKIP。
- 图片：将上述真实命令日志渲染成本地 HTML 后截图。
- 边界：未注册、未认领、未调用发布接口、未使用 API Key；该图不代表已完成平台接入或真实发布。
