# Research: sources/llvm-project/lldb/source/Plugins/Instruction/RISCV/EmulateInstructionRISCV.cpp

## Purpose
This file implements LLDB's RISC-V instruction emulator and single-step breakpoint predictor. Unlike the MIPS64 emulator, it performs local table-driven decoding into typed C++ instruction variants and then executes those variants through a visitor.

## Important APIs/data structures
The major data structures are `InstrPattern`, `DecodeResult`, `RISCVInst` variants from the headers, and the local `PATTERNS` decode table. Register helpers translate RISC-V GPR/FPR encodings to LLDB register numbers. The nested `Executor` visitor implements instruction semantics. `RISCVSingleStepBreakpointLocationsPredictor` handles LR/SC atomic sequences for software single stepping.

## Control flow
`ReadInstruction` reads PC, decodes memory at PC through `ReadInstructionAt`, stores `m_decoded`, and sets a 16-bit or 32-bit opcode. `Decode` determines encoded instruction length, chooses RV32/RV64 pattern eligibility from `ArchSpec`, matches `PATTERNS`, and calls the pattern's decode function. `EvaluateInstruction` visits `m_decoded`, optionally ignoring branch conditions, and auto-advances PC if execution did not write PC. The executor covers integer arithmetic, branches/jumps, loads/stores, RV64 word operations, M extension division/multiplication edge cases, atomics, and many F/D floating-point instructions.

## Dependencies
The file depends on RISC-V instruction-description headers, POSIX RISC-V register info providers, LLDB emulation/memory/register/unwind APIs, LLDB logging, LLVM APFloat/APInt helpers, and LLVM error utilities.

## Integration points
The plugin supports RISC-V triples and any, PC-modifying, and prologue/epilogue instruction types. It supplies a function-entry unwind plan using SP as CFA and RA/FP as same-value registers. Memory helpers set LLDB emulation contexts for stack pushes/pops and register loads/stores. The breakpoint predictor integrates with LLDB's single-step logic to avoid breaking inside LR/SC atomic sequences incorrectly.

## Risks
`GetRegisterInfo` uses `llvm_unreachable` for unsupported generic registers, so unexpected generic queries can crash debug builds. `ReadInstructionAt` always reads 32 bits even for compressed instructions, which is normal for decode but assumes readable memory beyond a 16-bit instruction. Some floating-point semantics are partial: FSQRT returns false, and FCSR rounding/exception handling depends on APFloat status mapping. LR/SC execution is modeled as a recognized four-instruction sequence, while predictor logic handles broader bounded sequences; unusual atomics may not emulate. Decode coverage is tied to `PATTERNS`, so unsupported extensions return false.

## Test/build signals
Build signals include successful compilation of the large visitor and pattern table. Runtime tests should cover RV32/RV64 decode selection, compressed instruction decode, PC auto-advance sizes, branch condition handling, stack-pointer/frame-pointer contexts, load/store memory contexts, atomic single-step prediction, and floating-point exception flag updates.
