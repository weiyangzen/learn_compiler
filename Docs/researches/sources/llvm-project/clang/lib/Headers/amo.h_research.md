# Research: sources/llvm-project/clang/lib/Headers/amo.h

Source group: `group-004923-a439862836f4`
Grouped report: `Docs/researches/groups/group-004923-a439862836f4_research.md`

## `sources/llvm-project/clang/lib/Headers/amo.h`
- Purpose: GCC-compatibility header for PowerPC atomic memory operation intrinsics, mapped onto Clang AMO builtins.
- Symbols/configuration: defines load-operation FC codes (`_AMO_LD_*`) and store-operation codes (`_AMO_ST_*`), then provides typed 32-bit/64-bit signed and unsigned wrappers like `amo_lwat_add`, `amo_ldat_smax`, `amo_stdat_umin`.
- Dependencies/integration: depends on `<stdint.h>` and Clang builtins such as `__builtin_amo_lwat`, `__builtin_amo_ldat_s`, `__builtin_amo_stwat_s`; wrapped in `extern "C"` for C++ consumers.
- Risks/study notes: no local target guard, so correctness depends on frontend builtin availability; memory-order semantics are not surfaced here, so users must understand the underlying instruction/builtin contract separately.
