# Research: sources/linux/arch/arm64/kvm/trace_handle_exit.h

## Purpose
This header defines tracepoints focused on arm64 KVM exit handling details that are not covered by the broader trace set: WFI/WFE execution, HVC calls, debug-register writes, generic sysreg trap handling, individual sysreg accesses, and guest debug configuration changes.

## Important APIs/data structures
- Trace events:
  `kvm_wfx_arm64`, `kvm_hvc_arm64`, `kvm_arm_set_dreg32`, `kvm_handle_sys_reg`, `kvm_sys_access`, `kvm_set_guest_debug`.
- `kvm_sys_access` captures `struct sys_reg_params` plus `struct sys_reg_desc`-derived metadata such as register name and `(Op0, Op1, CRn, CRm, Op2)`.
- Includes `sys_regs.h` specifically to use those sysreg structures in the tracepoint signature.

## Control flow
- No independent control flow is implemented here, but the declared events correspond to the arm64 exit-dispatch path:
  wait-for-event/instruction exits,
  HVC handling,
  sysreg handling in `kvm_handle_sys_reg()`,
  debug state configuration.
- `TP_fast_assign` blocks snapshot the relevant arguments at the exit point before the handler mutates vCPU state further.

## Dependencies
- `linux/tracepoint.h`.
- `sys_regs.h` for `struct sys_reg_params` and `struct sys_reg_desc`.
- Linux trace-event infrastructure and string helpers such as `str_write_read()`.

## Integration points
- Included by the local `trace.h` aggregator.
- Directly supports `sys_regs.c` and related exit-handling code, where the tracepoints are emitted around trapped sysreg and debug activity.
- Useful for correlating exit causes with descriptor-table dispatch decisions.

## Risks
- `kvm_sys_access` trusts the descriptor pointer passed by callers. If an unknown access uses a placeholder or null descriptor inconsistently, trace output can be incomplete or misleading.
- The file contains a duplicated assignment to `__entry->Op0` in `kvm_sys_access`; it is harmless because the same field is written twice, but it is a small maintainability smell and suggests hand-edited trace code.
- Tracepoint churn in exit paths can affect observability overhead if enabled heavily on trap-intensive workloads.

## Test/build signals
- Build signal: correct compilation depends on tracepoint prototypes matching the caller-visible sysreg structures.
- Runtime signal: enabling these tracepoints in `tracefs` shows fine-grained sysreg and exit activity, especially useful when validating trap decode coverage.
