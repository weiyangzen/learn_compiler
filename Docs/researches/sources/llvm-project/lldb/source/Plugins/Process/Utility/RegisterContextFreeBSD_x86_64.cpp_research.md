# Research: sources/llvm-project/lldb/source/Plugins/Process/Utility/RegisterContextFreeBSD_x86_64.cpp

## Purpose
Provides FreeBSD x86_64 register metadata and supports i386 compatibility metadata with x86_64 user-area offsets.

## Important APIs/data structures
Defines FreeBSD `GPR`, `DBG`, and `UserArea` layouts, debug-register offset macros, instantiates `g_register_infos_x86_64`, lazily builds an adjusted i386 `RegisterInfo` vector, and implements metadata pointer/count selection.

## Control flow
Construction initializes cached `m_register_info_p` and `m_register_count` based on the target machine. For `x86`, it copies the i386 table from `RegisterContextFreeBSD_i386` and updates offsets through the x86_64 register-info include fragment. For `x86_64`, it returns the native static table.

## Dependencies
Depends on FreeBSD i386 metadata, POSIX x86 register definitions, `llvm::once_flag` for thread-safe one-time initialization, and the x86_64 register-info include fragment.

## Integration points
Used by FreeBSD x86/x86_64 process contexts and core-file code to interpret register blocks in the target ABI layout.

## Risks
The adjusted i386 vector depends on one-time initialization and macro side effects. Struct layout must match FreeBSD kernel definitions; debug-register offsets include a 16-entry `DBG` layout.

## Test/build signals
Build signals include successful macro expansion for both native and adjusted tables. Runtime signals include correct register display for x86_64 and i386 processes on FreeBSD amd64.
