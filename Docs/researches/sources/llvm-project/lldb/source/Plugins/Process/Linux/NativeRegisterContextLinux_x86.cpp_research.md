# Research: sources/llvm-project/lldb/source/Plugins/Process/Linux/NativeRegisterContextLinux_x86.cpp

## Purpose
This file implements LLDB's native Linux register context for i386 and x86_64 targets. It handles GPR, FPR, XSAVE/FXSAVE, AVX YMM, MPX, debug registers, syscall metadata, and mmap syscall metadata.

## Important APIs/data structures
The file defines register-number arrays and register sets for i386 and x86_64 GPR/FPU/AVX/MPX. Important APIs include factory creation, `DetermineArchitectureViaGPR`, `ReadRegister`, `WriteRegister`, `ReadAllRegisterValues`, `WriteAllRegisterValues`, `ReadFPR`, `WriteFPR`, feature detection, XSTATE conversion helpers, `GetSyscallData`, `GetMmapData`, and `GetDR`. Important storage includes `FPR`/XSAVE state, `YMM`, `MPX`, `RegInfo`, `m_gpr_x86_64`, and `m_iovec`.

## Control flow
The constructor selects `RegisterContextLinux_i386` on 32-bit hosts or `RegisterContextLinux_x86_64` on 64-bit hosts, sets register index ranges, allocates CPU-sized XSTATE storage, and records the FPR offset base. Register reads use raw ptrace paths for GPR/debug registers and XSTATE paths for FPR/vector registers. `ReadFPR` first probes `NT_X86_XSTATE`, then falls back to FXSAVE regsets. AVX and MPX values are assembled from or split into XSAVE subfields. All-register save/restore serializes GPR plus FPR/XSTATE and also writes `orig_eax/orig_rax` to `-1` to avoid instruction-pointer decrement behavior after interrupted syscalls.

## Dependencies
Dependencies include `NativeRegisterContextLinux`, `NativeRegisterContextDBReg_x86`, `RegisterContextLinux_x86`, `RegisterContext_x86`, x86 register enums, Linux `NT_X86_XSTATE`/`NT_PRXFPREG`, CPUID helpers, and `NativeThreadLinux`.

## Integration points
`NativeThreadLinux` owns this context through the common factory. The inherited DBReg x86 base uses `GetDR` and raw register operations for hardware debug registers. Syscall and mmap metadata integrate with process-level remote syscall helpers.

## Risks
XSAVE buffer size must match the CPU/kernel-supported size or `PTRACE_SETREGSET` can fail. Feature availability depends on both CPU and kernel XCR0 state. The code must preserve x86 subregister semantics, floating-point tag conversion, and overlapping XMM/YMM storage. MPX support is legacy and gated dynamically.

## Test/build signals
i386 and x86_64 Linux builds cover the compile guards. Behavioral tests should cover GPR subregisters, AVX YMM reads/writes, XSAVE fallback to FXSAVE, MPX feature gating where available, hardware debug registers, syscall injection metadata, and all-register save/restore.
