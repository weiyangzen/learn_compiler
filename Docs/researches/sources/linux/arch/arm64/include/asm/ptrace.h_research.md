# Research: sources/linux/arch/arm64/include/asm/ptrace.h

## Purpose
This header defines arm64 trap-frame layout and register-access helpers for exceptions, ptrace, syscall tracing, and low-level user/kernel register manipulation.

## Important APIs/data structures
Important content includes EL and initial-PSTATE constants (`CurrentEL_EL1`, `INIT_PSTATE_EL1`, etc.), AArch32 CPSR compatibility bits, `NO_SYSCALL`, and the core `struct pt_regs`, which embeds `user_pt_regs`, syscall bookkeeping, PMR state, SDEI TTBR1, and stack-frame metadata. Useful helpers include `in_syscall()`, `forget_syscall()`, `user_mode()`, `compat_user_mode()`, `regs_irqs_disabled()`, `user_stack_pointer()`, `regs_get_register()`, `pt_regs_read_reg()`, `pt_regs_write_reg()`, `regs_return_value()`, `regs_set_return_value()`, `regs_get_kernel_argument()`, `instruction_pointer()`, and `frame_pointer()`.

## Control flow
The header’s runtime logic focuses on interpreting a trap frame safely. Compatibility helpers translate between compat PSR and native PSTATE with explicit DIT-bit remapping. `regs_get_register()` validates 8-byte offsets and switches over known fields. `regs_return_value()` sign-extends 32-bit compat return values for legacy audit consumers. Mode predicates choose between native and compat stack-pointer interpretation. Compile-time branches gate AArch32 helpers on `CONFIG_COMPAT`.

## Dependencies
It depends on `uapi/asm/ptrace.h`, `asm/stacktrace/frame.h` for embedded frame metadata, `asm/cpufeature.h` and GIC priority definitions for PMR interpretation, and generic Linux types/bug macros.

## Integration points
Syscall tracing, ptrace, signal delivery, kprobes, exception handling, and stack unwinding all use `pt_regs`. `asm/syscall.h` and `asm/syscall_wrapper.h` rely on the exact register layout here. `asm/processor.h` startup helpers also assume the `stackframe` subobject has the documented final-frame invariant.

## Risks
`struct pt_regs` is a hard ABI between assembly entry code and C. The embedded `stackframe` metadata means unwinder correctness depends on this layout. The compat-mode translation helpers are easy to get wrong because AArch32 and AArch64 bit assignments differ slightly, especially for DIT handling. The `static_assert` on 16-byte alignment catches one critical contract, but many other layout invariants remain implicit.

## Test/build signals
There is an explicit `static_assert(IS_ALIGNED(sizeof(struct pt_regs), 16))` and `WARN_ON` for misaligned offsets in `regs_get_register()`. Broader validation comes from ptrace tests, signal-delivery tests, syscall tracing, exception entry/exit, and compat userspace execution. Breakage here typically causes immediate trap-handling failures or incorrect register reporting.
