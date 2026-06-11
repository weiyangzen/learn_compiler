# Research: sources/llvm-project/clang/test/CodeGen/attr-target-x86-mmx.c

Source group: `group-005753-c2a9a2cb9504`
Grouped report: `Docs/researches/groups/group-005753-c2a9a2cb9504_research.md`

## `sources/llvm-project/clang/test/CodeGen/attr-target-x86-mmx.c`
Purpose: checks that an x86 target attribute enabling `sse2` still yields the expected `+mmx` feature set for MMX intrinsics. The function `shift` calls multiple `_mm_*` operations and the check only looks at the final `"target-features"` string. Integration is target-feature closure testing; low complexity.
