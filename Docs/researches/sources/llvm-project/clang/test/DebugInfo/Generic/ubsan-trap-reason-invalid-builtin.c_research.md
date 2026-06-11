# Research: sources/llvm-project/clang/test/DebugInfo/Generic/ubsan-trap-reason-invalid-builtin.c

Source group: `group-005802-9949ec4eac10`
Grouped report: `Docs/researches/groups/group-005802-9949ec4eac10_research.md`

## `sources/llvm-project/clang/test/DebugInfo/Generic/ubsan-trap-reason-invalid-builtin.c`
Purpose: validates invalid builtin usage (`__builtin_clz(0)`-style condition) traps with reason `8` and message metadata. Key symbol is `invalid_builtin`. Integration is builtin sanitizer lowering; risk is exact builtin-check semantics.
