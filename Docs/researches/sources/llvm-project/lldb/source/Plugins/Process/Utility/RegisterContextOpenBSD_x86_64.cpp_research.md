# Research: sources/llvm-project/lldb/source/Plugins/Process/Utility/RegisterContextOpenBSD_x86_64.cpp

## Purpose
Provides OpenBSD x86_64 register metadata and native layout definitions.

## Important APIs/data structures
Defines OpenBSD amd64 `GPR`, `DBG`, and `UserArea`, debug-register offset macro, instantiates `g_register_infos_x86_64`, and implements selection/count helpers.

## Control flow
Construction selects the static x86_64 metadata table and count. The helper functions accept only `llvm::Triple::x86_64`.

## Dependencies
Depends on the paired header, POSIX x86 register definitions, and `RegisterInfos_x86_64.h`.

## Integration points
Used by OpenBSD x86_64 process register contexts.

## Risks
Unlike FreeBSD and NetBSD x86_64 files, this implementation has no i386 compatibility path. Debug-register offsets are relative to `DBG`, so process code must use matching register transfer semantics.

## Test/build signals
Build signals include x86_64 metadata expansion. Runtime signals include correct OpenBSD amd64 register and debug-register interpretation.
