# Research: sources/linux/arch/powerpc/platforms/powernv/opal-call.c

## Purpose
This file is the generated-feeling but hand-maintained wrapper layer for OPAL calls. It centralizes interrupt-state handling, optional tracepoint instrumentation, and exports one C function per OPAL token.

## Important APIs/Data Structures
- `opal_call(...)`: the core wrapper that executes one OPAL call with the required MSR and interrupt handling.
- Trace helpers under `CONFIG_TRACEPOINTS`:
  - `__trace_opal_entry()`
  - `__trace_opal_exit()`
  - `opal_tracepoint_regfunc()`
  - `opal_tracepoint_unregfunc()`
- `OPAL_CALL(name, opcode)` macro: expands into dozens of wrapper functions such as `opal_rtc_read()`, `opal_pci_reset()`, `opal_validate_flash()`, and `opal_mpipl_update()`.
- Per-CPU recursion guard `opal_trace_depth` and static key `opal_tracepoint_key`.

## Control Flow
- `opal_call()`:
  - Reads `MSR`, notes whether the MMU is enabled, and records that SRR/HSRR may be clobbered.
  - Clears external interrupts in the outgoing MSR.
  - If the MMU is already off, calls `__opal_call()` directly.
  - Otherwise disables hard IRQs, optionally emits tracepoint entry/exit hooks, performs the OPAL call, and restores interrupt flags.
- Tracepoint registration toggles a static key so inactive tracing has near-zero cost.
- Each exported OPAL wrapper produced by `OPAL_CALL` simply forwards eight arguments plus a fixed opcode to `opal_call()`.

## Dependencies
- Low-level assembly entrypoint `__opal_call()`.
- OPAL API token definitions from `<asm/opal-api.h>`.
- Trace infrastructure, jump labels, and per-CPU storage when `CONFIG_TRACEPOINTS` is enabled.
- PowerPC interrupt and MSR helpers.

## Integration Points
- This is the common call surface used by almost every other PowerNV/OPAL file.
- Tracepoints provide visibility into firmware interactions for tracing tools.
- The wrapper preserves architecture expectations around real-mode vs virtual-mode OPAL invocation and interrupt masking.

## Risks
- Because all OPAL services funnel through this layer, mistakes here affect the entire platform.
- The tracing recursion guard is necessary because tracing itself may perform OPAL calls; without it recursion would spiral.
- Wrapper coverage must stay synchronized with the set of OPAL tokens used by the rest of the platform.

## Test/Build Signals
- Built unconditionally into core PowerNV support.
- Trace-specific code depends on `CONFIG_TRACEPOINTS`; otherwise the trace helper compiles to a no-op path.
- Indirect runtime validation comes from successful use of the many exported OPAL wrappers by other subsystems.

