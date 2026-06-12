# Research: sources/llvm-project/libc/src/__support/OSUtil/linux/riscv/vdso.h

## Purpose
This header supplies riscv Linux vDSO symbol metadata for the generic `vdso::Symbol` cache. It maps `VDSOSym` enum values to architecture-specific exported symbol names and symbol versions.

## Important APIs/Data Structures
Important APIs are `LIBC_INLINE constexpr cpp::string_view symbol_name(VDSOSym sym)`, `LIBC_INLINE constexpr cpp::string_view symbol_version(VDSOSym)`. Mapped symbols include `RTSigReturn` -> `__vdso_rt_sigreturn`, `GetTimeOfDay` -> `__vdso_gettimeofday`, `ClockGetTime` -> `__vdso_clock_gettime`, `ClockGetRes` -> `__vdso_clock_getres`, `GetCpu` -> `__vdso_getcpu`, `FlushICache` -> `__vdso_flush_icache`, `RiscvHwProbe` -> `__vdso_riscv_hwprobe`.

## Control Flow
Control flow is constexpr switch dispatch on `VDSOSym`; unknown or unsupported symbols return an empty string, which causes the generic vDSO cache to skip lookup.

## Dependencies
Dependencies are visible through includes: libc support headers "src/__support/CPP/string_view.h", "src/__support/OSUtil/linux/vdso_sym.h".

## Integration Points
Integration point is `linux/vdso.h`, which includes this file for the target architecture and uses the returned names/versions while populating the global vDSO cache.

## Risks
Risks: symbol names and versions are part of the kernel vDSO ABI; a wrong string prevents fast-path resolution and silently forces syscall fallbacks in higher layers.

## Test/Build Signals
Build signal is successful inclusion in the relevant support target and focused unit coverage of the public helpers exposed by the header.
