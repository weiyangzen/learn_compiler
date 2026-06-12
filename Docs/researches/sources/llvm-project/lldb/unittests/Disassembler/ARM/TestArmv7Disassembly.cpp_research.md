# Research: sources/llvm-project/lldb/unittests/Disassembler/ARM/TestArmv7Disassembly.cpp

## Purpose
This file tests LLDB disassembly of ARMv7E-M floating-point instructions, especially Cortex-class VFP/FP encodings.

## Important APIs/Data Structures
Like the ARM64 test, the fixture initializes LLVM target infrastructure and `DisassemblerLLVMC`. The test uses `ArchSpec("armv7em--")`, raw instruction bytes, `Disassembler::DisassembleBytes`, `InstructionList`, and mnemonic extraction through `Instruction::GetMnemonic`.

## Control Flow
The test disassembles three 32-bit instruction encodings corresponding to `vmov`, `vcvt.f64.s32`, and `vmov.f32`. If no ARM disassembler is present, the body returns without failure. When available, it checks that exactly three instructions were produced and that each mnemonic matches the expected FP operation.

## Dependencies
The file depends on LLVM ARM target support, LLDB core disassembler classes, the LLVMC disassembler plugin, target execution context support, and GoogleTest. It is only built when CMake sees `ARM` in `LLVM_TARGETS_TO_BUILD`.

## Integration Points
The test checks that LLDB's disassembler can pass the correct ARM subarchitecture context to LLVM MC and correctly expose decoded instructions through LLDB's instruction abstraction.

## Risks
Only mnemonics are asserted; operand rendering and instruction length are indirectly covered through instruction count. Unsupported-target builds silently skip runtime assertions.

## Test/Build Signals
Passing on ARM-enabled builds shows ARMv7E-M FP instructions decode through LLDB's plugin path and retain expected mnemonic names.
