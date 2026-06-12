# Research: sources/llvm-project/lldb/source/Plugins/Process/Utility/RegisterContextLinux_i386.cpp

## Purpose
Provides Linux i386 register metadata, user-area layout details, and Linux-specific `orig_eax` metadata for the shared POSIX x86 register layer.

## Important APIs/data structures
Defines Linux i386 `GPR`, `FPR_i386`, and `UserArea` structs, debug-register and FPR-size macros, instantiates `g_register_infos_i386`, and implements `GetGPRSizeStatic`, `GetRegisterInfo`, `GetRegisterCount`, and `GetUserRegisterCount`.

## Control flow
Construction passes an `orig_eax` `RegisterInfo` record to the `RegisterContextLinux_x86` base. Metadata lookup supports both `x86` and `x86_64` machine tags returning the i386 table.

## Dependencies
Depends on `RegisterContextLinux_x86.h`, `RegisterContextPOSIX_x86.h`, and `RegisterInfos_i386.h`.

## Integration points
Used by Linux i386 process contexts and by Linux x86_64 compatibility metadata generation for i386 register layouts.

## Risks
The hard-coded debug-register offset base `0xFC` and the user-area struct must match Linux kernel/user ABI. `orig_eax` is Linux-specific and must remain distinct from normal `eax`.

## Test/build signals
Build signals include successful i386 register-info expansion. Runtime signals include correct i386 register values, syscall-origin register visibility, and hardware debug-register behavior on Linux.
