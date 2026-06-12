# Research: sources/llvm-project/lldb/tools/lldb-server/SystemInitializerLLGS.cpp

## Purpose
This file implements LLDB subsystem initialization and termination for the lightweight LLGS/server runtime.

## Important APIs/Data Structures
It selects a host object-file plugin (`Mach-O`, `PECOFF`, `XCOFF`, or `ELF`) and conditionally includes instruction emulation plugins for ARM, LoongArch, MIPS, MIPS64, and RISCV.

## Control Flow
`Initialize` first calls `SystemInitializerCommon::Initialize`, initializes the host object-file plugin, then initializes target instruction emulators based on compile-time architecture macros. `Terminate` shuts them down in reverse around `SystemInitializerCommon::Terminate`.

## Dependencies
It depends on LLDB object-file and instruction plugins selected by platform/architecture and `SystemInitializerCommon`.

## Integration Points
`lldb-server.cpp` uses `SystemInitializerLLGS` before dispatching `gdbserver` or `platform` modes.

## Risks
Compile-time architecture detection controls emulator availability; cross-debugging needs may differ from host macro choices. Termination order must mirror initialization for plugin correctness.

## Test/Build Signals
Signals are successful `lldb-server` startup on each host platform and plugin availability for supported instruction emulation paths.
