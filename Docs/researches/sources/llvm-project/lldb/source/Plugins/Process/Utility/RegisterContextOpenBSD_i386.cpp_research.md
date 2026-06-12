# Research: sources/llvm-project/lldb/source/Plugins/Process/Utility/RegisterContextOpenBSD_i386.cpp

## Purpose
Provides OpenBSD i386 register metadata and native GPR/debug layout definitions.

## Important APIs/data structures
Defines OpenBSD `GPR`, `dbreg`, `FPR_i386`, and `UserArea`, debug-register macros, instantiates `g_register_infos_i386`, and implements GPR size, register table lookup, and count.

## Control flow
Construction records the target architecture. Metadata lookup only accepts `llvm::Triple::x86` and returns the static i386 table.

## Dependencies
Depends on the paired header, POSIX x86 definitions, and `RegisterInfos_i386.h`.

## Integration points
Used by OpenBSD i386 process register contexts.

## Risks
The debug-register offset macro is based on `dbreg` rather than embedding in `UserArea`, so it must match how OpenBSD exposes debug registers. Unsupported machine kinds assert.

## Test/build signals
Build signals include i386 table expansion. Runtime signals include correct OpenBSD i386 register and debug-register display.
