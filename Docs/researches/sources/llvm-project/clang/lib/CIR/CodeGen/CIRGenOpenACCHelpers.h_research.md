# Research: sources/llvm-project/clang/lib/CIR/CodeGen/CIRGenOpenACCHelpers.h

Source group: `group-004864-4f471a122538`
Grouped report: `Docs/researches/groups/group-004864-4f471a122538_research.md`

## `sources/llvm-project/clang/lib/CIR/CodeGen/CIRGenOpenACCHelpers.h`
Purpose: tiny header-only helpers for translating Clang OpenACC enums/identifiers into MLIR OpenACC enum values.

Important symbols/configuration:
- `convertOpenACCModifiers(OpenACCModifierKind)`: maps Clang bitflags to `mlir::acc::DataClauseModifier`, with a special fixup for `always` because MLIR models it as combined `alwaysin | alwaysout`.
- `decodeDeviceType(const IdentifierInfo *)`: converts OpenACC device-type spellings (including `nullptr` for `*`) into `mlir::acc::DeviceType` via `StringSwitch`.

Dependencies:
- Clang OpenACC AST declarations and MLIR OpenACC dialect enums.

Integration role:
- Shared conversion layer used by clause emission code to keep enum/string mapping centralized and consistent.

Risks:
- `static_assert` ties Clang and MLIR enum bit layouts together; upstream enum changes will break compilation, which is good for safety but creates maintenance coupling.
- `decodeDeviceType` only recognizes the listed spellings.

Study notes:
- Small file, but important because it defines ABI-like enum translation assumptions between Clang AST and MLIR OpenACC IR.
