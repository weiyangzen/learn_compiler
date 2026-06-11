# Research: sources/llvm-project/clang/test/CodeGen/tls-maxalign-modflag.c

Source group: `group-005776-1bf0a72588ea`
Grouped report: `Docs/researches/groups/group-005776-1bf0a72588ea_research.md`

## `sources/llvm-project/clang/test/CodeGen/tls-maxalign-modflag.c`
Purpose: checks PS4/PS5-specific module metadata for max TLS alignment. `main` is incidental; the meaningful output is `llvm.module.flags` containing `"MaxTLSAlign", i32 256`, and the risk is target ABI metadata omission.
