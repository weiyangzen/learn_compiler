# Research: sources/llvm-project/clang/test/CodeGen/wrapv-lshr-sanitize.c

Source group: `group-005777-dde1bc09357f`
Grouped report: `Docs/researches/groups/group-005777-dde1bc09357f_research.md`

## `sources/llvm-project/clang/test/CodeGen/wrapv-lshr-sanitize.c`
Sanitizer interaction test ensuring `-fwrapv` suppresses shift-base UBSan instrumentation for `a << b`. The single function `lsh_overflow` validates plain `shl` emission; integration role is option precedence between signed-overflow semantics and sanitizer insertion.
