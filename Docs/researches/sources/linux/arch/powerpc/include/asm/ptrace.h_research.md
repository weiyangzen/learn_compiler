# Research: sources/linux/arch/powerpc/include/asm/ptrace.h

## Purpose
Defines the PowerPC saved-register layout for kernel entry and supplies the inline helpers used by ptrace, syscall tracing, signal code, kprobes, and low-level exception return paths to interpret and modify that state.

## Important APIs/data structures
The central type is `struct pt_regs`, which overlays the user-visible register frame with architecture-private fields such as trap metadata, KUAP/PKEY state, and BookE-specific exception-save registers. The header also defines stack-frame sizing constants, syscall trace hooks, return-IP/MSR setters, trap decoding helpers, register-query helpers, and stack/register accessors like `regs_get_register()`, `regs_get_kernel_stack_nth()`, and `regs_get_kernel_argument()`.

## Control flow
Exception and syscall entry save volatile state into `pt_regs` using the fixed layout described here. Return-path helpers update `nip`, `msr`, trap flags, or return values and invalidate cached SRR/HSRR state when necessary. Higher-level tracing and probing code uses the offset/query helpers to inspect registers, decode syscall success, or walk the saved kernel stack.

## Dependencies
The header depends on UAPI ptrace definitions, `asm/reg.h`, PACA support, thread-info macros, and several config-specific features such as KUAP, PKEY, BookE exception save areas, and SCV support on Book3S 64-bit.

## Integration points
This is a foundational contract for entry assembly, ptrace, seccomp/syscall tracing, signal delivery, perf/kprobes register inspection, and stack dumping. Many other PowerPC headers and source files depend on `pt_regs` field offsets and the trap/return semantics encoded here.

## Risks
The structure layout must stay exactly aligned with assembly save code and UAPI expectations, so even small field changes are high risk. The trap-word flag overloading and SCV-versus-syscall return conventions also make the helper semantics easy to misuse if a caller assumes one execution model across all configurations.

## Test/build signals
Build signals are strong because entry code, ptrace, tracing, and probing all compile against this layout. Runtime confidence requires correct syscall tracing, signal frame construction, register dumps, single-step/probe behavior, and recoverable exception handling on both 32-bit and 64-bit kernels.
