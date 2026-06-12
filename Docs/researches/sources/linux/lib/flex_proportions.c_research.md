# Research: sources/linux/lib/flex_proportions.c

## Purpose

`flex_proportions.c` measures event-type proportions over time using exponentially decaying history with lazy per-type aging.

## Important APIs and Data Structures

- `struct fprop_global` holds the global event counter, current period, and sequence counter.
- `struct fprop_local_percpu` holds a per-type counter, last reflected period, and lock.
- `fprop_global_init()` and `fprop_global_destroy()` manage global state.
- `fprop_new_period()` advances aging periods.
- `fprop_local_init_percpu()` and destroy manage per-type state.
- `__fprop_add_percpu()`, `fprop_fraction_percpu()`, and `__fprop_add_percpu_max()` update and query proportions.

## Control Flow

Global initialization seeds the total event counter with `1` to avoid zero denominators. New periods sum total events, subtract the decayed amount, increments the period under a seqcount write section, and returns whether meaningful events remain. Local counters reflect period changes lazily: when updated or queried, the code locks the local state, decays its counter by the period delta or zeros it if too old, and records the new period. Fraction reads retry around the global sequence count to avoid period-transition races. The max-add path computes whether adding `nr` would exceed a requested fraction and clamps or drops the addition.

## Dependencies

The implementation depends on percpu counters, seqcounts, raw spinlocks, interrupt save/restore, CPU count, integer division helpers, and constants from `linux/flex_proportions.h`.

## Integration Points

Callers define one global domain and one local counter per event type. Event producers call add helpers, period owners call `fprop_new_period()`, and policy code reads fractions for proportional throttling or accounting.

## Risks

The caller must serialize period transitions. Per-CPU counter approximation can temporarily skew fractions, so the code clamps denominator behavior defensively. Very large period jumps zero local counters. `__fprop_add_percpu_max()` uses integer arithmetic and may clamp additions rather than preserve exact requested counts.

## Test and Build Signals

Signals include initialization/destruction without leaks, fractions remaining bounded by denominator, decay across one and many periods, lazy local reflection after period changes, max-fraction saturation, and concurrency tests with readers retrying around seqcount updates.
