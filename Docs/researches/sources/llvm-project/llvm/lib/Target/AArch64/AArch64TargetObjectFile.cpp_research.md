# Research: sources/llvm-project/llvm/lib/Target/AArch64/AArch64TargetObjectFile.cpp

Source group: `group-006421-775c1d6b664c`
Grouped report: `Docs/researches/groups/group-006421-775c1d6b664c_research.md`

## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64TargetObjectFile.cpp`
Purpose: implements AArch64-specific object-file lowering for ELF and Mach-O, especially relocations, execute-only text handling, DWARF/TLS emission, and pointer-authenticated symbol support.

Important symbols/configuration:
- `EmitAArch64DebugTLSLocation` is a hidden CLI flag controlling DWARF TLS location emission with `DTPREL`.
- `AArch64_ELFTargetObjectFile::Initialize` sets:
  - `PLTPCRelativeSpecifier = AArch64::S_PLT`
  - `SupportIndirectSymViaGOTPCRel = true`
  - `SupportDebugThreadLocalLocation` from the CLI flag
  - `ELF::SHF_AARCH64_PURECODE` on the implicit `.text` section when `FeatureExecuteOnly` is enabled.
- `emitPersonalityValueImpl` emits authenticated personality references when `MachineModuleInfoELF` says signed personalities are enabled, using discriminator `0x7EAD` and `AArch64PACKey::IA`.
- `getIndirectSymViaGOTPCRel` differs by format:
  - ELF uses `MCSpecifierExpr(..., AArch64::S_GOTPCREL)` and permits constant folding into the expression.
  - Mach-O emits `foo@GOT - .` form and asserts no extra offset support.
- `getAuthPtrSlotSymbolHelper` builds/stashes synthetic linker-private `$auth_ptr$...` slot symbols whose payload is an `AArch64AuthMCExpr`.
- `isExecuteOnlyFunction` checks per-function subtarget `genExecuteOnly()` and text section kind.
- ELF section selection overrides rewrite text section kind to `ExecuteOnly`.
- `getDebugThreadLocalSymbol` returns `S_DTPREL`-qualified symbol expressions.

Dependencies:
- Uses AArch64 MC layer pieces (`AArch64MCAsmInfo`, `AArch64TargetStreamer`, `AArch64AuthMCExpr`, relocation specifiers from base info).
- Depends on `MachineModuleInfoELF/MachO`, `MCContext`, `MCExpr`, `MCStreamer`, `Mangler`, `Module`, and DWARF EH encodings.

Integration role:
- Sits below code generation and above assembly/object emission, translating AArch64 ABI/object-format requirements into MC expressions, section flags, and emitted symbols.
- Handles ELF vs Mach-O divergence explicitly rather than via generic TLOF defaults.

Risks:
- Pointer-auth logic is ABI-sensitive: discriminator/key/address-diversity mismatches would break runtime authentication.
- Mach-O path has a hard assert against GOT PC-relative extra offsets; callers must respect that contract.
- Execute-only behavior depends on per-function subtarget state and section kind propagation; misclassification could affect code/data accessibility.
- The debug TLS emission feature is behind a hidden flag, so behavior may differ across invocations in non-obvious ways.

Study notes:
- The helper around auth pointer slot symbols is a good place to trace how pointer-auth metadata becomes concrete linker-visible symbols.
- Compare ELF and Mach-O GOT/TType implementations to see exactly where AArch64 object-format behavior diverges from generic LLVM defaults.
- The `.text` section flag mutation in `Initialize` matters even for the implicitly created empty section, not just explicitly chosen sections.
