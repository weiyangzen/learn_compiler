# Research: sources/llvm-project/libc/test/src/__support/OSUtil/linux/vdso_test.cpp

## Purpose
This file smoke-tests Linux vDSO symbol lookup and typed invocation for time, CPU, signal-restorer, instruction-cache flush, RISC-V hardware probe, and getrandom support where symbols are present.

## Important APIs/Data Structures
The central type is `vdso::TypedSymbol<vdso::VDSOSym::...>`. Tested symbols include `GetTimeOfDay`, `Time`, `ClockGetTime`, `ClockGetTime64`, `ClockGetRes`, `GetCpu`, `RTSigReturn`, `FlushICache`, `RiscvHwProbe`, and `GetRandom`. The file also defines a local `riscv_hwprobe` struct and a test signal handler.

## Control Flow
Each test constructs a typed symbol and returns early if the symbol is unavailable. Available time symbols are called and checked for monotonic or positive results. `RTSigReturn` installs a `SIGPROF` handler using `SA_RESTORER`, raises the signal, verifies the handler ran, and restores the old action. Other tests call optional vDSO helpers with safe inputs and validate success or populated metadata.

## Dependencies
It depends on Linux vDSO support, syscall/osutil support, signal and time header macros/types, libc `sigaction` and `raise`, kernel time types, and syscall headers.

## Integration Points
The tests validate that libc's vDSO symbol table and typed wrappers match Linux ABI signatures. They provide early warnings for symbol enum/type mismatches across architectures.

## Risks
Most tests become no-ops when a vDSO symbol is absent, so coverage varies by architecture and kernel. The clock monotonic test assumes two immediate calls advance in either nanoseconds or seconds, which is usually true but timing-sensitive. `RTSigReturn` manipulates process signal handlers and must restore state correctly.

## Test/Build Signals
Passing shows available vDSO symbols can be resolved and called with expected ABI signatures. Skipped-by-return cases are normal on kernels or architectures without a given symbol.
