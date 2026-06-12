# Research: sources/llvm-project/lldb/unittests/UnwindAssembly/ARM64/CMakeLists.txt

## Purpose
This CMake file defines the ARM64 instruction-emulation unwind unit-test target.

## Important APIs/Data Structures
The target is `Arm64InstEmulationTests`, built from `TestArm64InstEmulation.cpp`. It links LLVM `Support` and `${LLVM_TARGETS_TO_BUILD}` along with LLDB unwind, disassembler, ARM64 instruction, process utility, core, symbol, and target libraries.

## Control Flow
The file directly calls `add_lldb_unittest` with source, LLVM target components, and link libraries.

## Dependencies
Dependencies include `lldbPluginUnwindAssemblyInstEmulation`, `lldbPluginDisassemblerLLVMC`, `lldbPluginInstructionARM64`, and `lldbPluginProcessUtility`.

## Integration Points
It connects ARM64 unwind-plan regression tests to the LLDB unit-test build when selected by the parent CMake file.

## Risks
The target assumes AArch64 support is present through parent gating. Link dependencies must include both disassembly and emulation plugins.

## Test/Build Signals
Build failures indicate missing target backend support or plugin linkage for ARM64 unwind emulation.
