# 冷链记录二进制模式的编译与流式取证

fixtures/program.txt 是一份源码样例，fixtures/inputs.json 是对应的合成业务输入。manifest.json 记录交接时的原始字节指纹。

## 对接约定

源声明给出长度、字节序、条件与校验范围。未知版本字节仍和已登记版有同样的同步及帧头；在本协议下可继续依据长度边界查后续原件，而业务字段需另有布局。size 只包括附段字节，flags 的最低位表示有附段。sum8 对之后的校验字节以前、从 version 开始的所有字节求模 256 和。channel 中以设备和运输程号区分独立片段，blocks 中每个字符串是一个可分别送到的十六进制块。

## 检查输入

使用 Python 3.11 或更新版本，仅需标准库。运行 `python3 -m unittest -v` 核验实际目录及资料。运行 `python3 fixture_tool.py inspect` 查看源文件行数和输入项，`python3 fixture_tool.py show` 可原样显示源码。--fixtures 参数接受另一份同结构的交接目录。数字、字符、缩进及换行均保留为交接时记录的内容。
