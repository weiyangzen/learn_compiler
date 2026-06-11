# Research: sources/llvm-project/llvm/lib/Target/AArch64/AArch64AsmPrinter.cpp

Source group: `group-006398-2a760be881a2`
Grouped report: `Docs/researches/groups/group-006398-2a760be881a2_research.md`

## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64AsmPrinter.cpp`
- **Purpose:** final AArch64 machine-code printer from `MachineInstr` to `MCInst`/assembler directives, with a large amount of manual lowering for pseudos, metadata sections, security features, and ABI-specific fixups.
- **Key symbols/config:** class `AArch64AsmPrinter`; CLI flag `aarch64-ptrauth-auth-checks`; state such as `SectionToImportedFunctionCalls`, `HwasanMemaccessSymbols`, `ShouldEmitWeakSwiftAsyncExtendedFramePointerFlags`; central dispatcher `emitInstruction`; major helpers `emitStartOfAsmFile`, `emitEndOfAsmFile`, `emitFunctionEntryLabel`, `emitAttributes`, `recordIfImportCall`.
- **Feature areas visible here:** Arm64EC alias emission; XRay sled emission; KCFI checks; HWASan stub synthesis; jump-table lowering; MOPS pseudo expansion; stackmap/patchpoint/statepoint/fault map emission; Windows SEH directives; pointer-auth sign/auth/branch/check sequences; TLS descriptor call sequences; Mach-O IFUNC stub/helper emission.
- **Dependencies/integration:** sits on top of `AsmPrinter`, `MCStreamer`, `AArch64MCInstLower`, `AArch64TargetStreamer`, object-format-specific `MachineModuleInfo*`, `AArch64Subtarget`, `AArch64FunctionInfo`, and IR constants like `ConstantPtrAuth`. It consumes metadata/module flags from earlier passes and emits object-format sections, relocations, aliases, and notes.
- **Risks:** this file is heavily platform- and subtarget-conditional, with many `assert`/`report_fatal_error` paths for unsupported combinations; pointer-auth behavior varies by FPAC, deactivation symbols, and CLI override; helper routines temporarily replace `STI` in some emission paths; import-call optimization depends on precise COFF bookkeeping.
- **Study notes:** start from `emitInstruction` as the dispatch map, then follow the specialized lowerers by topic. For current repository subset A, Arm64EC-related alias emission here complements `AArch64Arm64ECCallLowering.cpp`.
