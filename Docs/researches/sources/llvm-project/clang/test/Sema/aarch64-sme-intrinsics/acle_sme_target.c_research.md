# Research: sources/llvm-project/clang/test/Sema/aarch64-sme-intrinsics/acle_sme_target.c

Source group: `group-006043-630661faf3ea`
Grouped report: `Docs/researches/groups/group-006043-630661faf3ea_research.md`

## `sources/llvm-project/clang/test/Sema/aarch64-sme-intrinsics/acle_sme_target.c`
Purpose: checks target-feature gating and streaming-mode requirements for SME intrinsics.

Important symbols/configuration: positive cases use `__attribute__((target("sme")))`, `target("arch=armv8-a+sme")`, and `target("+sme")` on streaming `__arm_inout("za")` functions calling `svld1_hor_za8`, `svld1_hor_vnum_za32`, and `svst1_ver_za16`. The negative `undefined` function has `target("+sme")` and ZA state but is not streaming; `svst1_ver_vnum_za64` must fail with “builtin can only be called from a streaming function”.

Dependencies/integration: includes `<arm_sme.h>` but global RUN line enables only `+sve`. The file proves per-function target attributes are sufficient for SME intrinsics, but streaming semantics are independently enforced.

Risks/study notes: useful for separating “feature enabled” from “legal calling context”. ZA state alone is not enough; the function must also be streaming for these intrinsics.
