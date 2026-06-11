# Research: sources/llvm-project/llvm/lib/Target/AArch64/AArch64MCInstLower.cpp

Source group: `group-006405-e3eedcee3c52`
Grouped report: `Docs/researches/groups/group-006405-e3eedcee3c52_research.md`

## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64MCInstLower.cpp`
- Purpose: converts AArch64 `MachineInstr`/`MachineOperand` objects into MC-layer `MCInst`/`MCOperand` forms for assembly/object emission.
- Important symbols/config: `AArch64MCInstLower` implements symbol lowering per object format (`lowerSymbolOperandMachO`, `...ELF`, `...COFF`) plus operand lowering and final instruction lowering. `EnableAArch64ELFLocalDynamicTLSGeneration` affects ELF TLS lowering behavior.
- Dependencies: tied to `AsmPrinter`, `MCContext`, `MCExpr`/`MCSpecifierExpr`, `MachineModuleInfoCOFF`, `AArch64FunctionInfo`, triple/object-format logic, and AArch64 target flags (`AArch64II::*`, `AArch64::*` specifier bits).
- Integration role: last-stage backend lowering before streamer output. It is where AArch64 target flags become concrete relocation/specifier expressions, and where target/OS ABI quirks are encoded.
- Risks: object-format behavior is dense and easy to regress. Visible high-risk areas are ARM64EC COFF name aliasing/import handling, ELF TLS model selection plus signed-GOT interaction, and silent dropping of implicit operands/regmasks. `CATCHRET`/`CLEANUPRET` are normalized to plain `RET`, so EH lowering assumptions matter upstream.
- Study notes: the best reading path is `Lower` -> `lowerOperand` -> `LowerSymbolOperand` -> format-specific helpers. The COFF/ARM64EC path is especially ABI-specific; the ELF path shows how `AArch64FunctionInfo` state feeds relocation selection.
