# PHP Session LFI Exploit Tool
基于 `session.upload_progress` 和 LFI 漏洞的定制化 RCE 工具。

## 用法
`python php2shell_A1_tool.py --target <URL> ...`
#具体可以使用-h参数。
options:
  -h, --help            show this help message and exit
  --target TARGET       目标主机地址 (例: http://192.168.56.108)
  --LFIFILE LFIFILE     存在 LFI 漏洞的文件名或路径 (例: vuln.php 或 /path/vuln.php)
  --lfi-param LFI_PARAM
                        LFI 漏洞接收文件路径的参数名 (例: page, file)
  --depth DEPTH         路径穿越层级 (例: 4 代表 ../../../../)
  --session-dir SESSION_DIR
                        目标服务器 Session 文件存放目录 (例: /tmp/sessions/ 或 var/lib/php/sessions)
  --cmd-param CMD_PARAM
                        接收系统命令的自定义 GET 参数名 (避开 cmd 等敏感词)
  --cmd CMD             需要执行的系统命令 (例: whoami, id)
#如果需要使用较复杂命令或加上参数可以加上"" 如--cmd "ls -liah"
