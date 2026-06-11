# Research: sources/llvm-project/clang/test/Headers/openmp-device-functions-bool.c

Source group: `group-005825-171d2fe05841`
Grouped report: `Docs/researches/groups/group-005825-171d2fe05841_research.md`

## `sources/llvm-project/clang/test/Headers/openmp-device-functions-bool.c`
- Purpose: Verifies AMDGPU OpenMP device wrappers do not accidentally depend on `<stdbool.h>` and correctly represent OCKL boolean parameters/results.
- Notes: `test_fdot2` proves `ockl_bool` becomes `i1` at call boundaries even though it is stored as `i8` locally, and the C-only `use_my_bool` confirms user enums named `false/true` still behave independently.
