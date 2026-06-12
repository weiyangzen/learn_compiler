# Research: sources/llvm-project/lldb/unittests/Disassembler/ARM/TestArm64Disassembly.cpp

## Purpose
This file validates LLDB's LLVM MC-backed ARM64 disassembler on an ARMv8.1 instruction, ensuring newer atomic mnemonics are decoded when the target architecture is `arm64-apple-ios`.

## Important APIs/Data Structures
The fixture initializes all LLVM targets, asm printers, target MCs, and disassemblers, then initializes `DisassemblerLLVMC`. The test uses `ArchSpec`, `Address`, `Disassembler::DisassembleBytes`, `InstructionList`, `InstructionSP`, and `ExecutionContext`.

## Control Flow
The test disassembles two hard-coded 32-bit instructions from address `0x100`: `sub sp, sp, #0x10` and ARMv8.1 `cas x1, x2, [x3]`. If no disassembler is available, it treats the target as unsupported and skips assertions. Otherwise it checks the instruction count and verifies mnemonics `sub` and `cas`.

## Dependencies
Dependencies include `lldbCore`, `lldbTarget`, `lldbPluginDisassemblerLLVMC`, LLVM target initialization, and GoogleTest. Build inclusion is conditional through the Disassembler CMake file when ARM is in `LLVM_TARGETS_TO_BUILD`.

## Integration Points
This test exercises LLDB's generic disassembler API through the LLVMC plugin and LLVM ARM target tables. It provides regression coverage for architecture feature selection around ARMv8.1 instructions.

## Risks
The test is skipped when the ARM target is not linked, so configurations without ARM support get no signal. It asserts only mnemonics, not operands or feature diagnostics.

## Test/Build Signals
Passing on ARM-enabled builds indicates LLDB can instantiate the ARM64 LLVMC disassembler and decode both baseline and ARMv8.1 mnemonics from raw bytes.
