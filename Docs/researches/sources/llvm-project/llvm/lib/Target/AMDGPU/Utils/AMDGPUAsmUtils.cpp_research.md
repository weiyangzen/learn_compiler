# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/Utils/AMDGPUAsmUtils.cpp

Source group: `group-006464-c62c69fb5bc9`
Grouped report: `Docs/researches/groups/group-006464-c62c69fb5bc9_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/Utils/AMDGPUAsmUtils.cpp`
Purpose: Shared assembler/parser/inst-printer utility implementation for AMDGPU symbolic operands and format tables.

Important symbols/configuration:
- Generic lookup helpers:
  - `getNameFromOperandTable(...)` does binary search by encoding and respects per-entry subtarget predicates.
  - `getEncodingFromOperandTable(...)` scans by name and distinguishes unknown vs unsupported with `OPR_ID_*`.
- `DepCtr::DepCtrInfo`: bitfield metadata for dependency-counter operands, including width/shift/defaults and optional GFX constraints.
- `SendMsg`: tables and helpers for symbolic `sendmsg` IDs and message ops. Availability is GFX-dependent and includes both request and return-style messages.
- `WaitEvent`: symbolic encoding for `s_wait_event` masks, notably differing between GFX11 and GFX12+ syntax.
- `Hwreg`: very large name-to-hardware-register-ID table with many aliases and generation-specific entries; ordering matters because lookups prefer first valid entry at a shared encoding.
- `MTBUFFormat`: symbolic arrays and `Dfmt/Nfmt -> UFmt` translation tables for buffer formats on different architectures (`GFX10`, `GFX11`, plus older `Nfmt` naming variants).
- `Swizzle::IdSymbolic`, `VGPRIndexMode::IdSymbolic`, `UCVersion::getGFXVersions()` provide symbolic naming for other operand syntaxes and `s_version` codes.

Dependencies:
- `AMDGPUAsmUtils.h` for declarations and operand structs.
- `AMDGPUBaseInfo.h` and `SIDefines.h` for IDs, enum values, predicate helpers like `isGFX11Plus`, and format constants.
- Implicitly relies on `MCSubtargetInfo` predicate evaluation to choose legal names/encodings.

Integration role:
- Shared backend utility layer for textual AMDGPU assembly syntax and disassembly naming.
- Couples directly to instruction definitions in `SOPInstructions.td` where operands like `SendMsg`, `WaitEvent`, `hwreg`, `DepCtr`, and `GPRIdxMode` appear.

Risks:
- Table ordering is correctness-critical: comments explicitly require ascending encoding for binary search and primary-name-first ordering for aliases.
- Duplicate encodings across generations/aliases are common; wrong predicate ordering will silently change printed names.
- `Hwreg` is especially fragile because multiple names intentionally map to the same encoding with different subtarget conditions.
- Format translation arrays are effectively ABI-facing for assembler/disassembler behavior; enum/table drift against `SIDefines.h` would corrupt textual encoding round-trips.

Study notes:
- Best studied as “data tables plus two generic lookup primitives.”
- Cross-check comments about sync requirements: `Swizzle::IdSymbolic`, `VGPRIndexMode::IdSymbolic`, and many register/format tables must stay aligned with enums/constants elsewhere.
- `UCVersion::getGFXVersions()` is a compact summary of which GFX generations expose `s_version`.
