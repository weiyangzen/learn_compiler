# Research: sources/llvm-project/compiler-rt/lib/orc/sysv_reenter.x86-64.S

## Purpose

`sysv_reenter.x86-64.S` implements the x86-64 SysV lazy-reentry trampoline for ORC stubs. It saves machine state, resolves the target for the calling stub, patches the saved return address to the resolved implementation, and returns into it.

## Important APIs and Data Structures

The exported symbol is `__orc_rt_sysv_reenter` on x86-64. It calls `__orc_rt_resolve` on non-Apple targets or `___orc_rt_resolve` on Apple targets.

## Control Flow

The function builds a frame, saves GPRs, uses `fxsave64` for floating-point/SIMD state, reads the caller return address, subtracts 5 to recover the call instruction address, calls the resolver, stores the resolved target over the saved return address, restores FPU/SIMD and GPR state, and executes `ret` to enter the implementation.

## Dependencies

The file depends on x86-64 AT&T assembly, SysV call/return conventions, `fxsave64`/`fxrstor64`, the stub layout assumption, and `resolve.cpp`.

## Integration Points

This is the first-call path for x86-64 lazy stubs in ORC. It connects generated call stubs to the runtime resolver and then to controller-provided symbol addresses.

## Risks

The `return_address - 5` computation assumes the stub used a 5-byte call instruction. Stack alignment and complete register/FPU state preservation are essential. The trampoline returns by modifying the saved return address, so unwinding/debugging through this path can be delicate.

## Test and Build Signals

Build signals are successful x86-64 assembly. Runtime signals include lazy stubs resolving once and invoking the target with original argument and SIMD state preserved.
