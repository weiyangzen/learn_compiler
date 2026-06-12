# Research: sources/llvm-project/lldb/source/Plugins/Process/Utility/RegisterContextFreeBSD_powerpc.cpp

## Purpose
Provides FreeBSD PowerPC register metadata for 32-bit, 64-bit, and 32-bit-process-on-64-bit-kernel layouts.

## Important APIs/data structures
Defines `GPR64`, `GPR32`, `FPR`, and `VMX` native structs, instantiates PowerPC register tables through `RegisterInfos_powerpc.h`, and implements an abstract base plus `RegisterContextFreeBSD_powerpc32` and `RegisterContextFreeBSD_powerpc64`.

## Control flow
The base class records the target architecture but returns no usable metadata. The 32-bit subclass returns `sizeof(GPR32)` and `g_register_infos_powerpc32`. The 64-bit subclass returns `sizeof(GPR64)` and selects `g_register_infos_powerpc64_32` for `ppc` targets or `g_register_infos_powerpc64` otherwise.

## Dependencies
Depends on the paired header, `RegisterContextPOSIX_powerpc.h` for register enums and POSIX context expectations, and the included `RegisterInfos_powerpc.h` fragment.

## Integration points
Consumed by FreeBSD PowerPC process plugins that instantiate POSIX PowerPC contexts with platform-specific register tables and GPR sizes.

## Risks
The abstract base has `llvm_unreachable` in `GetRegisterInfo`, so it must not be used directly. The 64-bit count always uses the full 64-bit table size, which must remain compatible with the selected 64_32 table.

## Test/build signals
Build signals include successful PowerPC register-info macro expansion. Runtime signals are correct register count, GPR byte size, and register names for FreeBSD ppc/ppc64 targets.
