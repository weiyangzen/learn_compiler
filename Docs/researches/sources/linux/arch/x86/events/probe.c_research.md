# Research: sources/linux/arch/x86/events/probe.c

## Purpose
This file provides a small probing helper used by x86 PMU drivers to discover which MSR-backed events are present and should be exposed in sysfs.

## Important APIs/Data Structures
- `perf_msr_probe(struct perf_msr *msr, int cnt, bool zero, void *data)` walks a `perf_msr` table and returns an availability bitmask.
- `not_visible()` is a private sysfs callback used to temporarily suppress event-group visibility for unsupported counters.
- `struct perf_msr` is defined in the companion header and carries the MSR number, sysfs group, optional predicate, `no_check` override, and a visible-value mask.

## Control Flow
- The function rejects tables too large for `unsigned long` bitmasks.
- For each entry it optionally hides the sysfs group, skips empty entries, runs the optional feature test, reads the MSR safely, optionally rejects zero-valued counters, and then reenables sysfs visibility.
- Every accepted entry sets its bit in the returned availability mask.

## Dependencies
- Uses safe MSR access from `<asm/msr.h>`.
- Uses Linux sysfs attribute groups and bit helpers.

## Integration Points
- Called by PMU implementations such as `rapl.c` to determine which event groups should be exported and which counters should be enabled in PMU masks.
- Couples hardware discovery to sysfs exposure by mutating `attribute_group->is_visible`.

## Risks
- The helper assumes the caller's `perf_msr` table and attribute groups are mutable and long-lived.
- MSR presence probing is imperfect under virtualization, which the in-file comment calls out explicitly.
- The `cnt < BITS_PER_LONG` limitation means it does not scale past a single-word availability mask.

## Test/Build Signals
- Exported with `EXPORT_SYMBOL_GPL`, so link-time consumers depend on it.
- Good runtime signals are correct PMU sysfs event visibility and PMU `cntr_mask` values on machines with partial event support or virtualized MSR behavior.
