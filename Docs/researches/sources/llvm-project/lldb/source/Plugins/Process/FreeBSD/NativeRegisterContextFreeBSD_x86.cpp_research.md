# Research: sources/llvm-project/lldb/source/Plugins/Process/FreeBSD/NativeRegisterContextFreeBSD_x86.cpp

## Purpose
Implements the FreeBSD native register context for i386 and x86_64 hosts. It exposes LLDB register sets for general-purpose, floating-point, debug, AVX/YMM, and placeholder MPX registers, and maps LLDB register numbers to FreeBSD ptrace register storage.

## Important APIs/data structures
The file defines static register-number arrays and `RegisterSet` tables for i386 and x86_64. `NativeRegisterContextFreeBSD::CreateHostNativeRegisterContextFreeBSD` constructs `NativeRegisterContextFreeBSD_x86`, which owns GPR, FPR, DBR, and XSAVE buffers. `RegSetKind` dispatches operations across `GPRegSet`, `FPRegSet`, `DBRegSet`, `YMMRegSet`, and `MPXRegSet`. YMM values are reconstructed through `YMMSplitPtr`, `XStateToYMM`, and `YMMToXState`.

## Control flow
Construction chooses `RegisterContextFreeBSD_i386` on 32-bit hosts and `RegisterContextFreeBSD_x86_64` on 64-bit hosts, then caches register-set base offsets. `GetSetForNativeRegNum` classifies LLDB register numbers by target architecture. Individual reads call `ReadRegisterSet`, translate offsets into local buffers, and handle FPU tag word conversion or YMM split assembly. Writes read the owning set first, patch the requested bytes, then write the full set back. Bulk read/write intentionally cover only the GPR snapshot size.

## Dependencies
The implementation depends on FreeBSD ptrace requests such as `PT_GETREGS`, `PT_SETREGS`, `PT_GETFPREGS`, `PT_GETXMMREGS`, `PT_GETDBREGS`, `PT_GETXSTATE_INFO`, and `PT_GETXSTATE`. It relies on x86 CPU state definitions from `<x86/fpu.h>`, `<x86/specialreg.h>`, CPUID probing, LLDB x86 register enum tables, and `NativeProcessFreeBSD::PtraceWrapper`.

## Integration points
This file is the x86 specialization reached by `NativeThreadFreeBSD` register access. It integrates with `NativeRegisterContextDBReg_x86` for watchpoint and hardware breakpoint state and with the utility register-info classes that define byte offsets and register identities used by the LLDB protocol.

## Risks
YMM support depends on kernel XSAVE reporting and CPUID offsets; unsupported features surface as read/write errors. MPX register sets are advertised to keep LLDB register groups named, but direct MPX access returns an unrecognized-set error. Bulk register save/restore omits FPR, DBR, and extended state, which matters for callers expecting full architectural state.

## Test/build signals
The file is gated by `__i386__` or `__x86_64__`, so build coverage requires an x86 FreeBSD target. Static assertions check register-array sizes against utility register definitions. Runtime validation should include GPR read/write, FPU tag conversion, hardware watchpoint copying, and YMM behavior on systems with and without XSAVE YMM support.
