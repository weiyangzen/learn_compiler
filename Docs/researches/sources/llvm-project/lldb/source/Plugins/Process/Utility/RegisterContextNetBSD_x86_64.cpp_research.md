# Research: sources/llvm-project/lldb/source/Plugins/Process/Utility/RegisterContextNetBSD_x86_64.cpp

## Purpose
Provides NetBSD x86_64 register metadata and adjusted i386 compatibility metadata.

## Important APIs/data structures
Defines NetBSD amd64 `GPR`, `DBG`, and `UserArea` layouts, instantiates `g_register_infos_x86_64`, lazily builds adjusted i386 metadata, and stores selected register table, total count, and user count.

## Control flow
Construction chooses between an adjusted i386 vector and the native x86_64 table. The i386 path copies `RegisterContextNetBSD_i386` metadata and updates offsets through the x86_64 include fragment. User counts differ between i386 and x86_64.

## Dependencies
Depends on NetBSD i386 metadata, POSIX x86 register definitions, compiler/triple support headers, and `RegisterInfos_x86_64.h`.

## Integration points
Used by NetBSD x86 process contexts for native amd64 and compatibility i386 register interpretation.

## Risks
The lazy private vector is not explicitly once-protected. Struct comments indicate dependence on NetBSD `frame_regs.h` and `mcontext.h`; any kernel ABI drift affects offsets and counts.

## Test/build signals
Build signals include successful native and adjusted metadata generation. Runtime signals include correct register display for NetBSD amd64 and i386 compatibility processes.
