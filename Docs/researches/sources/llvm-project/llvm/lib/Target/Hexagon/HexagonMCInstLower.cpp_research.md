# Research: sources/llvm-project/llvm/lib/Target/Hexagon/HexagonMCInstLower.cpp

Source group: `group-006513-33bd2c5fad22`
Grouped report: `Docs/researches/groups/group-006513-33bd2c5fad22_research.md`

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonMCInstLower.cpp`
- Purpose: lowers `MachineInstr` operands and special Hexagon pseudo-instructions into `MCInst` form for asm/object emission.
- Important symbols: `GetSymbolRef`, `HexagonLowerToMC`, `HexagonMCExpr::VariantKind`, `HexagonMCInstrInfo::setMustExtend`, `extendIfNeeded`.
- Core logic: special-cases loop markers (`ENDLOOP0/1`) and patchable entry/exit/tail/event pseudos; otherwise builds a child `MCInst`, converts each `MachineOperand` kind into `MCOperand`, wraps immediates/symbol refs in `HexagonMCExpr`, then post-processes via `HexagonAsmPrinter::HexagonProcessInstruction` and const-extension logic.
- Dependencies: `HexagonAsmPrinter`, target MC expr/instr helpers, `MCSymbolRefExpr`, `MCBinaryExpr`, `MCConstantExpr`, machine operand target flags such as `MO_PCREL`, `MO_GOT`, `MO_LO16`, `HMOTF_ConstExtended`.
- Integration role: last-stage bridge from MIR to MC layer, including ABI/relocation-sensitive lowering.
- Risks: target flags directly control relocation variant; bad operand flags or missing operand kinds cause `llvm_unreachable`; FP immediates are bitcast and treated like integer constants, which is correct only because callers use them in GPR-setting contexts.
- Study notes: pay attention to the nested-inst packaging: lowered instruction is appended as `MCOperand::createInst(MCI)` to `MCB`, not emitted standalone.
