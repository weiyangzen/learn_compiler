# Research: sources/llvm-project/clang/test/Headers/arm-cmse-header-ns.c

Source group: `group-005825-171d2fe05841`
Grouped report: `Docs/researches/groups/group-005825-171d2fe05841_research.md`

## `sources/llvm-project/clang/test/Headers/arm-cmse-header-ns.c`
- Purpose: Negative test for non-secure CMSE availability on `thumbv8m.base-eabi` without `-mcmse`.
- Notes: `cmse_TT`/`cmse_TTT` remain usable, but `cmse_TTA`, `cmse_TTAT`, and their function-pointer forms must be undeclared; this documents feature gating in `<arm_cmse.h>` and guards against overexposing secure-only APIs.
