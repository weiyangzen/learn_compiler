# Research: sources/llvm-project/lldb/source/Plugins/Process/Utility/RegisterContextFreeBSD_i386.cpp

## Purpose
Provides FreeBSD i386 register metadata and native layout sizes for the POSIX x86 register machinery.

## Important APIs/data structures
Defines FreeBSD-specific `GPR`, `DBG`, `FPR_i386`, and `UserArea` layouts, debug-register offset macros, includes `RegisterInfos_i386.h` to instantiate `g_register_infos_i386`, and implements `GetGPRSize`, `GetRegisterInfo`, and `GetRegisterCount`.

## Control flow
Construction stores the target architecture through `RegisterInfoInterface`. Metadata lookup accepts `llvm::Triple::x86` and returns the static i386 table. Count and GPR size are derived from the static table and local GPR struct.

## Dependencies
Depends on the paired header, `RegisterContextPOSIX_x86.h` for x86 FPR/FXSAVE types and register metadata macros, and the generated/included `RegisterInfos_i386.h` fragment.

## Integration points
Consumed by FreeBSD x86 process contexts and by the FreeBSD x86_64 metadata provider when it needs i386 register info adjusted to 64-bit user-area offsets.

## Risks
The local structs must match FreeBSD kernel `reg.h` layout. Debug-register offsets are macro-expanded into metadata, so layout drift breaks hardware breakpoint/watchpoint access.

## Test/build signals
Build signals include successful expansion of `RegisterInfos_i386.h`. Runtime signals include correct i386 core/thread register display and debug-register offset behavior on FreeBSD.
