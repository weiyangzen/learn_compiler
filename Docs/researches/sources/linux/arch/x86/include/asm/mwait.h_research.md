# Research: sources/linux/arch/x86/include/asm/mwait.h

## Purpose
Defines x86 MONITOR/MWAIT/MWAITX/TPAUSE assembly helpers and the standard idle-loop helper that uses them when the CPU supports monitor-based sleeping.

## Important APIs/Data Structures
- `MWAIT_*`, `CPUID5_ECX_*`, and `MWAITX_*` macros describe hint and capability fields.
- `__monitor()`, `__monitorx()`, `__mwait()`, `__mwaitx()`, `__sti_mwait()`, and `__tpause()` are the low-level instruction wrappers.
- `mwait_idle_with_hints()` is the high-level idle helper used by x86 idle code.

## Control Flow
- `mwait_idle_with_hints()` exits immediately if rescheduling is already pending, clears CPU buffers for transient-execution mitigations, applies the CLFLUSH monitor bug workaround when needed, arms MONITOR on the current thread flags, then enters either `mwait` or `sti; mwait` depending on the interrupt-break hint.
- The AMD-only `mwaitx` path supports an explicit timer and does not need the transient-sampling buffer clear noted in the comments.

## Dependencies
- Depends on scheduler and idle infrastructure, x86 CPU-feature checks, and nospec buffer-clearing helpers.

## Integration Points
- Used by x86 idle loops and low-power wait paths that want to avoid IPIs when `need_resched` changes.
- Also integrates with speculation-mitigation code through `x86_idle_clear_cpu_buffers()`.

## Risks
- These are privileged CPU instructions with model-specific behavior. Entering them with the wrong hint bits or without the correct bug workarounds can cause hangs, poor wakeup latency, or #GP faults.
- The `sti; mwait` sequencing is intentionally delicate so interrupts cannot slip in before the wait instruction.

## Test/Build Signals
- Key runtime/build signals are CPU bug flags like `X86_BUG_MONITOR` and feature-dependent alternatives such as the CLFLUSH monitor workaround.
- Idle-state validation and power-management tests are the main evidence that these helpers are functioning correctly.
