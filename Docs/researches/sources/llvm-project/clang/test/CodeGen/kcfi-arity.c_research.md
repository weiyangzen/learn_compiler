# Research: sources/llvm-project/clang/test/CodeGen/kcfi-arity.c

Source group: `group-005768-7765d6e6a3cd`
Grouped report: `Docs/researches/groups/group-005768-7765d6e6a3cd_research.md`

## `sources/llvm-project/clang/test/CodeGen/kcfi-arity.c`
Purpose: verifies `-fsanitize-kcfi-arity` sets the expected module metadata and feature macro. There is no behavioral code beyond the feature check and metadata assertion `!"kcfi-arity", i32 1`. Dependencies are KCFI-enabled C and C++ compilation. Integration role: option-plumbing test for KCFI arity mode. Risk is configuration drift rather than IR logic.
