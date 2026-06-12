# Research: sources/llvm-project/lldb/unittests/Disassembler/RISCV/TestMCDisasmInstanceRISCV.cpp

## Purpose
This file tests LLDB's RISC-V LLVMC disassembler for control-flow classification and opcode byte dumping, including compressed and wider custom-length instruction encodings.

## Important APIs/Data Structures
The fixture initializes LLVM target infrastructure and `DisassemblerLLVMC`. Tests use `ArchSpec("riscv32-*-linux")`, `Disassembler::DisassembleBytes`, `InstructionList`, `Instruction::IsCall`, `Instruction::DoesBranch`, and `Opcode::Dump` into `StreamString`.

## Control Flow
`TestRISCV32Instruction` disassembles five branch/call/return encodings and checks call and branch predicates for each. `TestOpcodeBytePrinter` disassembles seven instructions of different byte widths and compares opcode dump strings, including 16-bit compressed, normal 32-bit, fake 64-bit, and 48-bit encodings.

## Dependencies
The file depends on LLVM RISC-V target support, LLDB disassembler/core APIs, `StreamString`, the LLVMC plugin, and GoogleTest. It is conditionally compiled when `RISCV` is in `LLVM_TARGETS_TO_BUILD`.

## Integration Points
The tests connect LLVM MC decoding to LLDB's higher-level instruction predicates and opcode presentation. The byte-printer coverage is important for disassembly UI and diagnostics where exact byte grouping matters.

## Risks
The tests assume the disassembler is available and do not skip on null `disass_sp`, unlike some ARM/x86 tests. Builds that include the source but lack functional RISC-V support will fail hard. The fake 64-bit and 48-bit encodings lock in formatting behavior for unusual instruction lengths.

## Test/Build Signals
Passing tests indicate RISC-V control-flow classification and opcode dump formatting remain stable across compressed, standard, and extended-width instruction encodings.
