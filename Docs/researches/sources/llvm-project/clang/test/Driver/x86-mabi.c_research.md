# Research: sources/llvm-project/clang/test/Driver/x86-mabi.c

Source group: `group-005820-c027e19d7699`
Grouped report: `Docs/researches/groups/group-005820-c027e19d7699_research.md`

## `sources/llvm-project/clang/test/Driver/x86-mabi.c`
Validates `-mabi=ms` / `-mabi=sysv` acceptance only on supported targets: Windows MSVC and UEFI accept MS ABI, Linux i386 accepts SysV, opposite combinations error. This is direct ABI mode gating in the driver.
