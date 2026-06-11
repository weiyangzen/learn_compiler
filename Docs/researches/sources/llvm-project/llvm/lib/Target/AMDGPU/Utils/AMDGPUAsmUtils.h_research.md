# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/Utils/AMDGPUAsmUtils.h

Source group: `group-006464-c62c69fb5bc9`
Grouped report: `Docs/researches/groups/group-006464-c62c69fb5bc9_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/Utils/AMDGPUAsmUtils.h`
Purpose: Declaration header for AMDGPU assembler utility tables, lookup APIs, and operand metadata structures.

Important symbols/configuration:
- Error/sentinel constants: `OPR_ID_UNKNOWN`, `OPR_ID_UNSUPPORTED`, `OPR_ID_DUPLICATE`, `OPR_VAL_INVALID`.
- `CustomOperand`: symbolic operand name, encoding, and optional subtarget predicate.
- `CustomOperandVal`: bitfield-style operand descriptor with decode/encode helpers, mask derivation, value validation, and subtarget support check. `Mask` defaults to `(1 << Width) - 1`.
- Namespace APIs mirror the `.cpp` tables:
  - `SendMsg`, `WaitEvent`, `Hwreg`
  - `MTBUFFormat` exported symbolic arrays and translation tables
  - `Swizzle`, `VGPRIndexMode`
  - `UCVersion::GFXVersion` and `getGFXVersions()`
  - `WMMAMods` constexpr symbolic-name arrays

Dependencies:
- Includes `SIDefines.h` and `llvm/ADT/StringRef.h`.
- Forward declares `StringLiteral` and `MCSubtargetInfo`.

Integration role:
- Public interface for asm parser / inst printer / other AMDGPU backend code needing symbolic operand conversions or table-driven operand encoding support.

Risks:
- `CustomOperandVal::Mask` depends on `Width`; extreme widths would make `1 << Width` hazardous, though visible table usage stays small.
- Header-level sync requirements with `SIDefines.h` enums are manual and easy to violate, especially for `WMMAMods`, `Swizzle`, and `VGPRIndexMode`.
- Because the API exposes raw arrays and sentinel integers, callers must handle unsupported/unknown cases carefully.

Study notes:
- This header defines the compact vocabulary needed to understand the `.cpp` tables.
- `CustomOperandVal` is the key reusable abstraction for packed immediate subfields.
