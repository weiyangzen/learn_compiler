# Research: sources/linux/arch/arm64/kvm/trace_arm.h

## Purpose
This header declares the main arm64 KVM tracepoint set. It covers guest entry/exit, faults, IRQ injection, MMIO emulation, cache maintenance intent, timer behavior, nested virtualization transitions, and forwarded sysreg traps.

## Important APIs/data structures
- Trace events defined here include:
  `kvm_entry`, `kvm_exit`, `kvm_guest_fault`, `kvm_access_fault`, `kvm_irq_line`, `kvm_mmio_emulate`, `kvm_mmio_nisv`, `kvm_set_way_flush`, `kvm_toggle_cache`, `kvm_timer_update_irq`, `kvm_get_timer_map`, `kvm_timer_save_state`, `kvm_timer_restore_state`, `kvm_timer_hrtimer_expire`, `kvm_timer_emulate`, `kvm_nested_eret`, `kvm_inject_nested_exception`, `kvm_forward_sysreg_trap`.
- Important printed fields include exception class/type, vCPU PC, IPA/FAR/ESR values, timer context indices, `HCR_EL2`, and sysreg encoding fields.
- It depends on tracepoint helper enums/symbol tables such as `kvm_arm_exception_type`, `kvm_arm_exception_class`, `kvm_mode_names`, and `kvm_exception_type_names`.

## Control flow
- There is no direct runtime logic besides tracepoint field capture and formatting, but the tracepoints map onto critical execution paths:
  guest run entry/exit,
  fault handling,
  MMIO decode,
  cache trap handling,
  timer save/restore/emulation,
  nested exception injection,
  and sysreg trap forwarding.

## Dependencies
- `asm/kvm_emulate.h` for vCPU state accessors and exception helpers.
- `kvm/arm_arch_timer.h` for timer-map and timer-context helpers.
- `linux/tracepoint.h` and Linux trace-event macros.

## Integration points
- Included by `trace.h`, then consumed by core arm64 KVM sources such as `sys_regs.c` and run-loop/exit handling code.
- The timer tracepoints integrate with the KVM arch timer subsystem and expose interactions that are otherwise hard to observe.
- Nested virtualization tracepoints read live vCPU sysregs like `HCR_EL2`, making them useful when diagnosing EL2 emulation behavior.

## Risks
- Tracepoint field capture dereferences live vCPU state; if call sites use invalid context or partially initialized objects, debugging instrumentation itself can become misleading.
- Tracepoint schemas become a de facto observability ABI for tooling. Renaming fields or changing semantics can break perf/ftrace-based diagnostics.
- Duplicate or inconsistent event coverage can hide timing-sensitive issues in guest exit paths.

## Test/build signals
- Build signal: Linux trace generation must succeed, including `TRACE_INCLUDE_PATH` and `TRACE_INCLUDE_FILE` handling.
- Runtime signal: `tracefs`/ftrace/perf can observe guest entry/exit, timer, and nested-virt events declared here.
- Diagnostic signal: the presence of `kvm_forward_sysreg_trap` complements sysreg emulation debugging when traps are passed to a higher-level handler instead of being locally consumed.
