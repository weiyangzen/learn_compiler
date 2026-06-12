# Research: sources/llvm-project/lldb/source/Plugins/Architecture/Arm/ArchitectureArm.cpp

## Purpose
Implements Arm-specific LLDB architecture behavior for plugin selection, Thumb/ARM address conversion, stop-info correction in Thumb IT blocks, Cortex-M exception unwind-plan repair, and trap validation.

## Important APIs and Data Structures
Core methods are `Initialize`, `Terminate`, `Create`, `OverrideStopInfo`, `GetCallableLoadAddress`, `GetOpcodeLoadAddress`, `GetArchitectureUnwindPlan`, and `IsValidTrapInstruction`. It uses ARM utility functions/macros such as `ARMConditionPassed`, `Bit32`, and `Bits32`, DWARF register constants, `UnwindPlan`, `RegisterContextUnwind`, `RegisterNumber`, and process memory reads.

## Control flow
The factory accepts only `llvm::Triple::arm`. `OverrideStopInfo` reads CPSR, identifies Thumb mode and ITSTATE, and clears thread stop info when the current IT-block condition will not execute. Callable address conversion sets bit 0 for Thumb alternate ISA; opcode address conversion clears bit 0. Cortex-M unwind repair detects exception-return LR patterns, determines whether FP registers were saved, builds a new unwind plan over current rows, and places saved GPR/FPR locations at CFA offsets while adjusting SP for stack alignment.

## Dependencies
Includes LLDB plugin, unwind, process, register, thread, logging, arch-spec, and ARM process utility headers plus LLVM endian helpers. The CMake target links `lldbPluginProcessUtility`, `lldbCore`, `lldbTarget`, `lldbUtility`, and LLVM `Support`.

## Integration points
The plugin is selected for Arm targets through `PluginManager`. Stop-info override affects stepping and breakpoint behavior inside conditional Thumb IT blocks. Address conversion is used by breakpoints, calls, and disassembly. Architecture unwind plans integrate with `UnwindLLDB` for Arm M-profile exception frames.

## Risks
The ARM-mode conditional-stop correction is disabled under `#if 0`, so only Thumb IT cases are active. Exception unwind repair is specific to 32-bit Arm M-class and assumes saved-frame layout from the architecture manual. Trap validation intentionally accepts both LLDB undef breakpoints and actual BKPT encodings, which is useful but permissive.

## Test/Build Signals
Build success for `lldbPluginArchitectureArm` is the compile signal. Runtime signals include correct stepping through Thumb IT blocks, correct breakpoint placement for Thumb addresses, valid Cortex-M backtraces across exception frames, and acceptance of expected ARM/Thumb trap encodings.
