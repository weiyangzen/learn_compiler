# Research: sources/llvm-project/lldb/source/Plugins/Process/Utility/RegisterContextWindows_x86_64.cpp

## Purpose
This file defines the static Windows x86_64 register metadata table consumed by `RegisterContextWindows_x86_64`. It maps a Windows-style GPR/XMM layout to LLDB names, offsets, encodings, DWARF/EHFrame numbers, generic register roles, and LLDB register numbers.

## Important APIs/data structures
Private `GPR` lays out 64-bit integer registers, `rip`, `rflags`, and segment registers. Private `FPReg` holds sixteen `XMMReg` values. `DEFINE_GPR` and `DEFINE_XMM` build `RegisterInfo` entries using offsets into these two structs. `g_register_infos_x86_64` contains 24 GPR/segment entries and 16 XMM entries. The class methods return this table, its size, user register count, and `sizeof(GPR)`.

## Control flow
The constructor asserts the target machine is `llvm::Triple::x86_64`. Calls to `GetRegisterInfo()`, `GetRegisterCount()`, `GetUserRegisterCount()`, and `GetGPRSize()` are simple static-data queries.

## Dependencies
It includes `RegisterContextWindows_x86_64.h`, `RegisterContext_x86.h`, `lldb-x86-register-enums.h`, and LLDB defines. It depends on x86_64 DWARF constants and `XMMReg` from the shared x86 header.

## Integration points
Windows process code can use this metadata to interpret native register buffers and expose registers to LLDB clients. Generic roles are assigned for PC, SP, FP, flags, and Windows x64 argument registers in rcx, rdx, r8, and r9.

## Risks
The static `GPR` layout must match the code that copies Windows thread context fields into LLDB's buffer. Segment register sizes are 16-bit while surrounding fields are 64-bit, so offsets are sensitive to struct packing/alignment. Only XMM registers are listed; AVX state is not represented here.

## Test/build signals
Build should catch missing x86 register enum names. Runtime tests should validate offsets, count `std::size(g_register_infos_x86_64)`, and generic argument mapping for the Windows x64 calling convention.
