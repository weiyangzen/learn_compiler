# Research: sources/llvm-project/clang/test/DebugInfo/Generic/cfi-icall-normalize2-debuginfo.c

Source group: `group-005802-9949ec4eac10`
Grouped report: `Docs/researches/groups/group-005802-9949ec4eac10_research.md`

## `sources/llvm-project/clang/test/DebugInfo/Generic/cfi-icall-normalize2-debuginfo.c`
Purpose: checks experimental integer normalization for CFI icalls and the corresponding normalized type metadata strings. Important symbols are `foo`, `bar`, `baz`, normalized manglings like `u3i32`, and artificial `__ubsan_check_cfi_icall` frames. Integration role is cross-language CFI signature normalization combined with debug metadata; risk is encoded-name churn and optimizer-dependent control-flow shape.
