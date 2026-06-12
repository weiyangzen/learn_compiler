# Research: sources/llvm-project/lldb/source/Plugins/Process/Utility/RegisterInfos_x86_64.h

## Purpose
This textual include defines the standard x86_64 POSIX `RegisterInfo` table and optional i386 offset update macros. It is intentionally not a normal modular header because includers provide architecture-specific register storage structs and debug-register offset macros.

## Important APIs/data structures
The main table is `static RegisterInfo g_register_infos_x86_64[]` under `DECLARE_REGISTER_INFOS_X86_64_STRUCT`. Macros generate GPRs, pseudo-register aliases, FXSAVE FPRs, ST/MM aliases, XMM, YMM, MPX, and debug registers. It also defines offset macros for `GPR`, `UserArea`, `FPR`, `FXSAVE`, `XSAVE`, BNDR/BNDC, and YMM register assembly.

## Control flow
There is no runtime flow in the table path. Macro expansion builds all descriptors, and a `static_assert` validates the count. Under `UPDATE_REGISTER_INFOS_I386_STRUCT_WITH_X86_64_OFFSETS`, the file emits statements that mutate an existing i386 `g_register_infos` table so WoW64 or x86-on-x86_64 contexts use x86_64 storage offsets.

## Dependencies
The file depends on LLDB x86 DWARF constants, `lldb-x86-register-enums.h`, `RegisterContextPOSIX_x86` containment/invalidation arrays, and includer-supplied structs/macros such as `DR_OFFSET`.

## Integration points
The table is consumed by POSIX x86_64 register contexts to expose generic PC/SP/FP/flags and SysV argument registers. Pseudo registers use contained/invalidate lists so writes to `rax`, `eax`, `ax`, `ah`, or `al` keep aliased cached values coherent.

## Risks
Offset calculations over XSAVE/FXSAVE and assembled YMM halves are easy to break when layout structs change. `GDB_REMOTE_OFFSET` prevents MPX/YMM remote offset overlap and must remain coordinated with remote protocol assumptions. The i386 update block mutates external state and relies on precise enum names.

## Test/build signals
`static_assert` validates `k_num_registers_x86_64`. Tests should cover alias invalidation, AVX/YMM register reads, MPX/debug register metadata, i386-on-64 offset updates, and GDB remote register packet compatibility.
