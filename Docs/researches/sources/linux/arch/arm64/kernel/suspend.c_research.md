# Research: sources/linux/arch/arm64/kernel/suspend.c

## Purpose
- Provides the C-side suspend/resume orchestration around the low-level assembly save/restore path.
- Restores architectural feature state after CPU resume and allocates per-CPU suspend context storage.

## Important APIs/Data Structures
- `sleep_save_stash` is the MPIDR-hash-indexed array of suspend context pointers used by `sleep.S`.
- `cpu_suspend_set_dbg_restorer` registers an early resume callback for hardware breakpoints.
- `cpu_suspend`, `__cpu_suspend_exit`, and `cpu_suspend_init` are the core entry points.
- Uses `struct sleep_stack_data` and `struct arm_cpuidle_irq_context`.

## Control Flow
- `cpu_suspend` validates finalized capabilities, reports pending MTE state, saves interrupt masking context, pauses function-graph tracing, switches IRQ masking mode, and enters cpuidle context tracking.
- `__cpu_suspend_enter` from assembly either returns nonzero on the suspend path or zero after `cpu_resume`.
- On suspend failure, `cpu_suspend` propagates the finisher error or forces `-EOPNOTSUPP` if the finisher incorrectly returns success.
- On resume, `__cpu_suspend_exit` removes the idmap, restores feature state such as CnP, DIT, PAN, breakpoint state, Spectre V4 mitigation, SME, and pointer-auth configuration.
- `cpu_suspend_init` allocates `sleep_save_stash` early using `mpidr_hash_size()`.

## Dependencies
- Depends on MTE, SME, pointer authentication, debug monitors, cpuidle IRQ-context helpers, graph tracing, and suspend assembly helpers.
- Uses `local_daif_save/restore` because suspend runs with debugging and interrupt masking constraints.

## Integration Points
- Main C bridge between generic suspend callers and `sleep.S`.
- The registered debug restorer lets breakpoint code repair state before debug exceptions are re-enabled.
- Early allocation via `early_initcall` makes the stash available before suspend usage.

## Risks
- Resume ordering is delicate; restoring feature state too late can expose transient faults when returning toward userspace.
- The function graph tracer is explicitly paused because suspend finishers may not return normally.
- A finisher that returns `0` after a failed suspend is treated as an API bug and converted to `-EOPNOTSUPP`.

## Test/Build Signals
- `early_initcall(cpu_suspend_init)` is a concrete boot-time build signal for context allocation.
- Feature-conditioned paths for KASAN, MTE, SME, PAN, DIT, and breakpoint restore imply configuration-sensitive suspend validation.
- The comments explicitly document the two return conventions of `__cpu_suspend_enter`, which is a useful probe point during debugging.
