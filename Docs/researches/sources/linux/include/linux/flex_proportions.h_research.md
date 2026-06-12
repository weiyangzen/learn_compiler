# Research: sources/linux/include/linux/flex_proportions.h

## Purpose
This header declares the flexible proportions API, a counter framework for tracking event shares over aging periods. It lets users maintain a global event count and per-CPU local event counts, then compute proportional fractions with bounded precision.

## Important APIs/Data Structures
- `FPROP_FRAC_SHIFT` and `FPROP_FRAC_BASE` define fraction precision and cap event counts per period.
- `struct fprop_global` holds a per-CPU event counter, current period, and sequence counter for period transitions.
- `struct fprop_local_percpu` holds a per-CPU local event counter, last-updated period, and raw spinlock protecting local period/numerator state.
- Global API: `fprop_global_init()`, `fprop_global_destroy()`, and `fprop_new_period()`.
- Local API: `fprop_local_init_percpu()`, `fprop_local_destroy_percpu()`, `__fprop_add_percpu()`, `__fprop_add_percpu_max()`, and `fprop_fraction_percpu()`.
- `fprop_inc_percpu()` is a safe inline increment wrapper using local IRQ disable/restore.

## Control Flow
Users initialize global and local counters, add events to both through the add helpers, periodically age the global period with `fprop_new_period()`, and query a local numerator/denominator fraction. The max-add helper can enforce a maximum fraction using the configured precision.

## Dependencies
The header depends on per-CPU counters, spinlocks, sequence counters, and GFP allocation flags.

## Integration Points
It is suitable for writeback, throttling, or resource distribution code that needs approximate proportions over time without centralizing every increment.

## Risks
Direct calls to `__fprop_add_percpu()` must respect locking/interrupt context; `fprop_inc_percpu()` handles local IRQ protection for simple increments. Period transitions require sequence synchronization. Precision is limited by `FPROP_FRAC_SHIFT`, and event counts must stay below the documented upper bound.

## Test/Build Signals
Build signals include per-CPU counter support and users compiling with this API. Runtime tests should validate initialization failure paths, period aging, fraction accuracy, max-fraction limiting, and concurrent per-CPU increments.
