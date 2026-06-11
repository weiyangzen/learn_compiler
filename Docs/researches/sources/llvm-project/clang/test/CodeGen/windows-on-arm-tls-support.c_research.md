# Research: sources/llvm-project/clang/test/CodeGen/windows-on-arm-tls-support.c

Source group: `group-005777-dde1bc09357f`
Grouped report: `Docs/researches/groups/group-005777-dde1bc09357f_research.md`

## `sources/llvm-project/clang/test/CodeGen/windows-on-arm-tls-support.c`
Syntax-only acceptance test for `__declspec(thread)` on Thumb Windows. It has no IR checks; integration role is semantic acceptance of TLS declarations for that target, and study value is just that the feature is supported without diagnostics.
