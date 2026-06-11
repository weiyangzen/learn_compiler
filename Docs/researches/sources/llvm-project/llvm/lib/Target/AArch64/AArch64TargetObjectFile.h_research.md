# Research: sources/llvm-project/llvm/lib/Target/AArch64/AArch64TargetObjectFile.h

Source group: `group-006421-775c1d6b664c`
Grouped report: `Docs/researches/groups/group-006421-775c1d6b664c_research.md`

## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64TargetObjectFile.h`
Purpose: declares the AArch64 target-lowering object-file classes for ELF, Mach-O, and COFF, exposing the format-specific overrides implemented in the companion `.cpp`.

Important symbols/configuration:
- `AArch64_ELFTargetObjectFile` overrides:
  - `Initialize`
  - `getIndirectSymViaGOTPCRel`
  - `emitPersonalityValueImpl`
  - `getExplicitSectionGlobal`
  - `SelectSectionForGlobal`
  - `getDebugThreadLocalSymbol`
  - plus AArch64-specific `getAuthPtrSlotSymbol`
- `AArch64_MachoTargetObjectFile` overrides:
  - constructor
  - `getTTypeGlobalReference`
  - `getCFIPersonalitySymbol`
  - `getIndirectSymViaGOTPCRel`
  - `getNameWithPrefix`
  - plus `getAuthPtrSlotSymbol`
- `AArch64_COFFTargetObjectFile` is currently just `TargetLoweringObjectFileCOFF` with no extra behavior.

Dependencies:
- Includes `Utils/AArch64BaseInfo.h` for AArch64 relocation/PAC enums and generic LLVM object-lowering headers.

Integration role:
- Provides the format-specific ABI/object emission interface that `AArch64TargetMachine` can instantiate through `TargetLoweringObjectFile`.
- The header makes clear that ELF and Mach-O need custom behavior, while COFF currently reuses the generic implementation.

Risks:
- The public surface exposes several non-generic hooks (`getAuthPtrSlotSymbol`, TLS debug symbol description, Mach-O naming override), indicating format-specific coupling that may need synchronized changes with MC/object-format code.
- The empty COFF subclass is a maintenance signal: if AArch64 COFF gains special relocation or section rules, this file is where divergence likely starts.

Study notes:
- This header is best read as a map of backend object-format specialization points.
- The asymmetry across ELF/Mach-O/COFF is informative: current backend complexity is concentrated in ELF and Darwin paths, especially around EH, GOT access, TLS debug info, and pointer authentication.
