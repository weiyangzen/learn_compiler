# Research: sources/llvm-project/clang/test/CodeGen/arm-poly64.c

Source group: `group-005748-98278b39ece2`
Grouped report: `Docs/researches/groups/group-005748-98278b39ece2_research.md`

## `sources/llvm-project/clang/test/CodeGen/arm-poly64.c`
- Purpose: ensures `poly64_t` is accepted and lowered on AArch32 when NEON is enabled.
- Important symbols/configuration: `RUN` targets `armv8.2a-arm-none-eabi` with `+neon`; `REQUIRES` allows either ARM or AArch64 backend registration; wrapper `test_poly64(poly64_t a)` returns its argument.
- Dependencies and integration role: `#include <arm_neon.h>` provides `poly64_t`; `FileCheck` expects a plain `ret i64 %0`, confirming the type maps cleanly to `i64` in LLVM IR.
- Risks: intentionally tiny, so it only proves type usability and IR representation, not arithmetic behavior.
- Study notes: this complements `arm-poly-add.c`; there the concern is operation semantics, here it is basic type availability and ABI representation.
