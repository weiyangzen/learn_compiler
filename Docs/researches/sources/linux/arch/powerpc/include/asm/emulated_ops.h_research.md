# Research: sources/linux/arch/powerpc/include/asm/emulated_ops.h

## Purpose
Tracks and reports emulated or alignment-faulted instruction usage on PowerPC, optionally surfacing perf events and warning counters.

## Important APIs/data structures
`struct ppc_emulated_entry` stores a name and atomic counter. The global `ppc_emulated` struct groups counters for specific instruction classes. `ppc_warn_emulated`, `ppc_warn_emulated_print()`, `__PPC_WARN_EMULATED()`, `PPC_WARN_EMULATED()`, and `PPC_WARN_ALIGNMENT()` form the reporting interface.

## Control flow
When `CONFIG_PPC_EMULATED_STATS` is enabled, warning macros increment the relevant counter and optionally print a warning. Both warning families also emit a perf software event; the alignment variant passes `regs->dar` as the fault address. Without stats enabled, only the perf event remains.

## Dependencies
Depends on `linux/atomic.h`, `linux/perf_event.h`, and config guards for Altivec, math emulation, VSX, and PPC64.

## Integration points
Used by instruction emulation and alignment exception handlers to expose behavior to perf, logs, and debug counters.

## Risks
The counter layout changes with config, so code must reference only fields that exist. Over-warning can also become noisy if `ppc_warn_emulated` is enabled in production.

## Test/build signals
Build signals include configs with and without emulated stats. Runtime confidence comes from perf event counts and optional warning output when emulated instructions are exercised.
