# Research: sources/llvm-project/lldb/source/Plugins/Process/Utility/RegisterContextNetBSD_i386.cpp

## Purpose
Provides NetBSD i386 register metadata and native layout definitions.

## Important APIs/data structures
Defines NetBSD `GPR`, `FPR_i386`, and `UserArea` layouts, debug-register offset/size macros, instantiates `g_register_infos_i386`, and implements GPR size, table lookup, and table count.

## Control flow
Construction records the target architecture. `GetRegisterInfo` accepts both `x86` and `x86_64` machines and returns the i386 table, supporting compatibility use. Count derives from the static table.

## Dependencies
Depends on the paired header, POSIX x86 register definitions, and `RegisterInfos_i386.h`.

## Integration points
Used by NetBSD i386 process support and by NetBSD x86_64 compatibility metadata generation.

## Risks
The `GPR` layout must match NetBSD `struct reg`; FPU union fields must match i386 pointer formats. Debug register offsets depend on the `UserArea` layout.

## Test/build signals
Build signals include i386 table macro expansion. Runtime signals include correct NetBSD i386 register and debug-register interpretation.
