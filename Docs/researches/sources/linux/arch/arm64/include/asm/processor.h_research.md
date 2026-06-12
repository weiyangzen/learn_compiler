# Research: sources/linux/arch/arm64/include/asm/processor.h

## Purpose
This header defines core arm64 task and thread execution-context layout, user address-space sizing rules, thread startup helpers, TLS accessors, vector-length state, and several architecture-specific process control hooks.

## Important APIs/data structures
Major definitions include user address-space constants like `TASK_SIZE`, `TASK_SIZE_32`, `STACK_TOP`, and `TASK_UNMAPPED_BASE`; execution-state structs `debug_info`, `cpu_context`, and especially `thread_struct`; vector state enums `vec_type` and `fp_type`; thread/vector helpers such as `thread_get_vl()`, `task_get_sve_vl()`, and `task_set_vl_onexec()`; startup helpers `start_thread_common()`, `start_thread()`, and `compat_start_thread()`; TLS selection through `task_user_tls()`; `task_pt_regs()`, `KSTK_EIP`, and `KSTK_ESP`; and prctl-facing macros for SVE/SME, PAC, tagged address ABI, and TSC control.

## Control flow
Runtime behavior here is concentrated in thread setup and state interpretation. Address-space macros select 32-bit or 64-bit limits based on `TIF_32BIT` and page-size configuration. `thread_get_cur_vl()` chooses between SVE and SME vector length based on `SVCR_SM_MASK`. `start_thread_common()` zeroes user GPR state by replacing `regs->user_regs`, preserves `syscallno` semantics for exec tracepoints, sets PMR if IRQ priority masking is used, and validates that the embedded final stack frame metadata is intact. `start_thread()` and `compat_start_thread()` then specialize PSTATE and stack-pointer setup for AArch64 or compat AArch32 userspace.

## Dependencies
The header depends on many low-level pieces: `asm/ptrace.h` for `pt_regs`, `asm/pointer_auth.h` for per-thread PAC keys, `asm/spectre.h` for mitigation enablement on exec, `asm/cpufeature.h` and `asm/sysreg.h` for feature/bit decisions, `vdso/processor.h`, and later `asm/fpsimd.h` for the prctl helper bindings.

## Integration points
This is the main interface between the scheduler/task model and arm64 architectural state. Context-switch code uses `thread_struct` and `cpu_context`. FPSIMD/SVE/SME code stores per-thread vector state here. Pointer authentication, MTE, GCS, tagged address ABI, and compat execution all extend the same structure. Exec and signal paths call the thread start helpers, while `task_pt_regs()` is a ubiquitous accessor for syscall, trap, and stacktrace code.

## Risks
`thread_struct` is ABI-like inside the kernel: assembly context-switch code, signal setup, ptrace, and usercopy whitelisting all depend on its exact layout. The `BUILD_BUG_ON` in `arch_thread_struct_whitelist()` protects only one portion of that contract. Address-space macros are configuration-heavy and can easily regress compat or 52-bit VA behavior. The `start_thread_common()` checks on `stackframe` metadata show that unwinder expectations are strict and any corruption there can break stack tracing immediately.

## Test/build signals
Build validation spans compat, SVE/SME, PAC, MTE, and GCS configuration matrices. Runtime signals include successful exec into 32-bit and 64-bit tasks, working TLS, correct vector-length prctls, stable context switching, valid stack traces after exec, and correct mitigation enablement. The header includes explicit `WARN_ON_ONCE()` checks for stack-frame invariants and a `BUILD_BUG_ON` for usercopy whitelist layout.
