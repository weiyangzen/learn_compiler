# Research: sources/llvm-project/lldb/source/Plugins/Process/Utility/RegisterContextLinux_x86_64.cpp

## Purpose
Provides Linux x86_64 register metadata, native user-area layout, and adjusted i386 metadata for compatibility processes.

## Important APIs/data structures
Defines Linux x86_64 `GPR`, `DBG`, and `UserArea`, debug-register offset macros, instantiates `g_register_infos_x86_64_with_base`, lazily builds a private adjusted i386 vector, and implements table/count/user-count selection.

## Control flow
Construction passes Linux `orig_rax` metadata to `RegisterContextLinux_x86`, then stores the selected table and counts. For `x86`, it copies i386 metadata from `RegisterContextLinux_i386` and updates offsets through the x86_64 include fragment; for `x86_64`, it returns the native table with base registers.

## Dependencies
Depends on Linux i386 metadata, the Linux x86 base, POSIX x86 FXSAVE definitions, and `RegisterInfos_x86_64_with_base.h`.

## Integration points
Used by Linux x86_64 process plugins to describe native and i386-compatible register blocks, including syscall-origin register state.

## Risks
The private adjusted i386 vector is lazily initialized without the `once_flag` protection used by the FreeBSD counterpart, so concurrent first access would be sensitive. Native struct offsets must match Linux core/user ABI.

## Test/build signals
Build signals include successful native and adjusted x86 metadata expansion. Runtime signals include correct register display for native amd64 and i386-on-amd64 Linux processes, plus `orig_rax` visibility.
