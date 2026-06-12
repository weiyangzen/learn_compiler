# Research: sources/llvm-project/lldb/unittests/UnwindAssembly/PPC64/CMakeLists.txt

## Purpose
This CMake file defines the PPC64 instruction-emulation unwind unit-test target.

## Important APIs/Data Structures
The target is `PPC64InstEmulationTests`, built from `TestPPC64InstEmulation.cpp`. It links LLVM `Support` and `${LLVM_TARGETS_TO_BUILD}`, plus LLDB unwind, disassembler, PPC64 instruction, process utility, core, symbol, and target libraries.

## Control Flow
The file calls `add_lldb_unittest` with source, LLVM components, and LLDB plugin libraries.

## Dependencies
Dependencies include `lldbPluginUnwindAssemblyInstEmulation`, `lldbPluginDisassemblerLLVMC`, `lldbPluginInstructionPPC64`, and `lldbPluginProcessUtility`.

## Integration Points
It wires PPC64 unwind-plan regression tests into the LLDB unit-test build under parent PowerPC target gating.

## Risks
The link list must stay aligned with instruction-emulation and disassembly plugin requirements. Parent gating must ensure PowerPC support exists.

## Test/Build Signals
Build failures indicate missing PowerPC target support or LLDB PPC64 plugin linkage.
