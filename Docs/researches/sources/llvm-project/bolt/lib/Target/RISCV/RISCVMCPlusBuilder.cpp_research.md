# Research: sources/llvm-project/bolt/lib/Target/RISCV/RISCVMCPlusBuilder.cpp

## Purpose
This file implements the RISC-V `MCPlusBuilder` for BOLT. It provides RISC-V-specific instruction classification, branch manipulation, relocation expression mapping, PLT analysis, address materialization, instrumentation snippets, and the public factory used by BOLT to instantiate the target builder.

## Important APIs/Data Structures
`RISCVMCPlusBuilder` derives from `MCPlusBuilder`. Small helpers select RV32/RV64 behavior: `isRV64()`, `regSize()`, `loadOpc()`, `storeOpc()`, and `atomicAddOpc()`. Core overrides include `getCalleeSavedRegs()`, `shouldRecordCodeRelocation()`, `isNoop()`, `isPseudo()`, `isIndirectCall()`, `hasPCRelOperand()`, `reverseBranchCondition()`, `replaceBranchTarget()`, `analyzeIndirectBranch()`, `createReturn()`, `createUncondBranch()`, `createCall()`, `createTailCall()`, `analyzeBranch()`, `getTargetSymbol()`, `getTargetExprFor()`, `analyzePLTEntry()`, `materializeAddress()`, and instrumentation-generation methods.

Important data structures are `MCInst`, `MCInstBuilder`, `MCOperand`, `MCSpecifierExpr`, `MCSymbolRefExpr`, `InstructionListType`, `BitVector`, and ELF RISC-V relocation constants.

## Control Flow
Instruction classification starts with opcode predicates for no-ops, pseudos, indirect calls, and PC-relative operands. Branch manipulation finds target operands by opcode, replaces them with `MCSymbolRefExpr`, and inverts conditional branch opcodes for branch reversal.

`analyzeBranch()` walks backward from a basic block end, ignoring pseudos and no-ops, to identify at most one conditional branch and one unconditional branch. `analyzeIndirectBranch()` currently recognizes the long tail-call shape `auipc` plus `jalr zero` and otherwise returns unknown. `analyzePLTEntry()` expects the standard RISC-V PLT sequence using `AUIPC`, `LD` or `LW`, `JALR`, and `NOP`, then computes the GOT target address from AUIPC and load offsets.

Code creation routines synthesize returns, unconditional branches, pseudo calls/tails, long tail calls, stack adjustment, register spills/reloads, atomics, trap/no-op instructions, address materialization through `%pcrel_hi`/`%pcrel_lo`, and instrumentation helper entry/exit blocks. Instrumented indirect calls save argument registers, convert the original call into a target-register load, materialize a call-site ID, materialize the handler address, and jump through it while preserving annotations on the final call.

## Dependencies
The file depends on LLVM RISC-V target descriptors (`RISCVMCAsmInfo`, `RISCVMCTargetDesc`), BOLT `MCPlusBuilder`, LLVM ELF relocation constants, MC context/instruction classes, subtarget feature information, and error handling. It uses generated RISC-V opcode and register enums provided by the target build.

## Integration Points
The exported `createRISCVMCPlusBuilder()` factory is the entry point used by BOLT target initialization. The builder's relocation and expression mapping integrates with BOLT's relocation reader/writer. Instrumentation methods integrate with BOLT's instrumentation runtime ABI by generating getters for `__bolt_num_counters`, `__bolt_instr_locations`, `__bolt_instr_tables`, and `__bolt_instr_num_funcs`, and by producing counter and indirect-call instrumentation snippets. Branch analysis and target-symbol extraction integrate with CFG construction and layout rewriting.

## Risks
Several behaviors are intentionally narrow. Indirect branch analysis only identifies one long tail-call pattern and does not resolve general jump tables. `evaluateMemOperandTarget()` is unimplemented and always returns false. `shouldRecordCodeRelocation()` uses `llvm_unreachable()` for unexpected relocation types. The immediate-loading sequence uses scratch registers `X5` and `X6`, which must remain acceptable in insertion contexts. Stack adjustment helper names are counterintuitive because one adds a negative immediate and the other a positive immediate. Instrumentation snippets assume particular scratch registers and RV32/RV64 load/store widths.

## Test/Build Signals
Build coverage comes from compiling `LLVMBOLTTargetRISCV` with generated RISC-V instruction metadata. Behavioral tests should cover RV32 and RV64 register size selection, branch inversion and target replacement, PLT entry analysis, pseudo call/tail generation, `%pcrel_hi`/`%pcrel_lo` materialization, relocation expression mapping for call/GOT/TLS/PC-relative forms, indirect-call instrumentation, counter increments, and no-op/trap creation. Unsupported relocation or indirect-branch shapes should be tested for clear failure or conservative unknown results.
