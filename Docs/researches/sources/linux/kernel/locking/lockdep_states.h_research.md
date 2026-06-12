# Research: sources/linux/kernel/locking/lockdep_states.h

## Purpose

`lockdep_states.h` is the central list of IRQ-related lock usage states consumed by lockdep macro expansion. It currently declares `HARDIRQ` and `SOFTIRQ` states.

## Important APIs and data structures

- The file provides `LOCKDEP_STATE(HARDIRQ)` and `LOCKDEP_STATE(SOFTIRQ)`.
- Including files define `LOCKDEP_STATE()` differently to generate enum entries, bit masks, strings, state names, read-state names, and verbose dispatch tables.

## Control flow

There is no executable control flow. The control flow is compile-time macro expansion: each state becomes used-in, used-in-read, enabled, and enabled-read variants in `lockdep_internals.h` and related string tables in `lockdep.c`.

## Dependencies

The file depends on the includer defining `LOCKDEP_STATE()` before inclusion. Its comment notes that `XXX_LOCK_USAGE_STATES` in `include/linux/lockdep.h` must be updated when states are added unless the design becomes dynamic.

## Integration points

`lockdep_internals.h` includes this file to build usage enums and masks. `lockdep.c` includes it to build `usage_str[]`, `state_names[]`, `state_rnames[]`, and `state_verbose_f[]`. `/proc/lockdep_stats` indirectly reports categories derived from these states.

## Risks

Because this file is included multiple times with different macro definitions, adding or renaming a state has wide compile-time effects. Any mismatch with public lockdep counts or string/bit assumptions can break compilation or invalidate IRQ inversion checks.

## Test/build signals

Compile-time expansion and the `LOCK_TRACE_STATES == LOCK_USAGE_STATES` assertion are the primary checks. Runtime signals appear as hardirq and softirq safe/unsafe usage fields in lockdep warnings and proc statistics.
