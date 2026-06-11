# Research: sources/llvm-project/llvm/lib/Target/ARM/Utils/ARMBaseInfo.cpp

Source group: `group-006490-d8620afac10b`
Grouped report: `Docs/researches/groups/group-006490-d8620afac10b_research.md`

## `sources/llvm-project/llvm/lib/Target/ARM/Utils/ARMBaseInfo.cpp`
Purpose: small utility implementation file for ARM encoding/assembly metadata, especially predicate block-mask growth and system-register lookup wrappers.

Important symbols/configuration:
- `expandPredBlockMask` grows a VPT/IT-style block mask with a `Then` or `Else` step.
- `ARMSysReg` lookup wrappers provide M-class system-register queries by encoding or APSR qualifier form.
- Includes generated tables from `ARMGenSystemRegister.inc`.
- `ARMBankedReg` namespace exposes generated banked-register lists.

Dependencies:
- Depends on `ARMBaseInfo.h` and generated system-register metadata.

Integration role:
- `expandPredBlockMask` is used by MVE VPT logic to build or recompute block masks.
- System-register wrappers provide backend/asm support code with stable lookup entrypoints around generated data.

Risks:
- `expandPredBlockMask` assumes masks are not already full and panics on unknown states.
- Generated-table interfaces mean encoding/layout changes in `.inc` generation must stay aligned with these wrappers.

Study notes:
- Even though small, this file is directly relevant to VPT block construction in this subset.
- The mask-expansion function encodes the exact finite-state progression of ARM predicate block masks.
