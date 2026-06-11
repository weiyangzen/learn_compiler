# Research: sources/llvm-project/llvm/lib/Target/AArch64/AArch64GenRegisterBankInfo.def

Source group: `group-006401-ff919dd23bff`
Grouped report: `Docs/researches/groups/group-006401-ff919dd23bff_research.md`

## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64GenRegisterBankInfo.def`

- Purpose: Defines static register-bank mapping tables and lookup helpers for AArch64 GlobalISel register-bank assignment; despite the name, this is hand-written table data plus helper logic, not generated TableGen output.
- Important symbols/config:
  - `PartMappings[]` enumerates canonical bank/bitwidth fragments: FPR 16/32/64/128/256/512 and GPR 32/64/128.
  - `ValMappings[]` encodes operand-bank breakdowns for common three-operand ops, cross-bank copies, FP extensions, and a special scalar shift case with 64-bit shift immediates.
  - `BankIDToCopyMapIdx[]` maps logical bank IDs to mapping families for copy lowering.
  - Key helpers: `getRegBankBaseIdxOffset`, `getValueMapping`, `getCopyMapping`, and `getFPExtMapping`; validation helpers (`checkPartialMap`, `checkValueMapImpl`, `checkPartialMappingIdx`) appear intended for internal consistency checks.
- Dependencies/integration:
  - Relies on `RegisterBankInfo`, `RegisterBank`, `TypeSize`, AArch64 bank IDs (`CCR`, `FPR`, `GPR`), and enum constants such as `PMI_*`, `First3OpsIdx`, `FirstCrossRegCpyIdx`, and `FPExt*Idx` that must stay synchronized with the surrounding class definition.
  - Serves as static data for `AArch64RegisterBankInfo` decision-making during GlobalISel bank selection/copy mapping rather than frame lowering or instruction emission directly.
- Risks:
  - Index arithmetic is fragile: correctness depends on table ordering matching comments and enum ranges exactly.
  - Size handling is intentionally limited: GPR copy mappings assert `Size <= 64` for cross-bank cases, and scalable types are only accepted on the FPR side with minimum size assumptions.
  - “Invalid” entries are represented by `{nullptr, 1}`, so downstream code must not treat every nonzero `NumBreakDowns` as usable without checking `BreakDown`.
- Study notes:
  - Read this as encoded policy tables plus thin index math, not as algorithmic logic.
  - The comments “must match” specific sentinel indices are critical; if modifying entries, verify all corresponding enum constants and offset formulas stay aligned.
