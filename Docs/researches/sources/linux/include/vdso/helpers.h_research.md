# Research: sources/linux/include/vdso/helpers.h

## Purpose
This header provides seqlock-style read/write helpers for safely sharing vDSO clock data between kernel writers and userspace readers.

## Important APIs/Data Structures
Important helpers include `vdso_is_timens_clock`, `vdso_read_begin`, `vdso_read_begin_timens`, `vdso_read_retry`, `vdso_write_seq_begin`, `vdso_write_seq_end`, `vdso_write_begin_clock`, `vdso_write_end_clock`, `vdso_write_begin`, and `vdso_write_end`.

## Control Flow
Readers spin while sequence values are odd, issue read barriers, read time data, and retry if the sequence changed. Writers increment sequence counters before and after updates with write barriers around data modification.

## Dependencies
It depends on architecture barriers, `vdso/datapage.h`, `vdso/processor.h`, and `vdso/clocksource.h`.

## Integration Points
It integrates with kernel timekeeping updates and generic vDSO fast paths. Time namespace pages are detected by `VDSO_CLOCKMODE_TIMENS` and odd sequence values.

## Risks
Barrier or `WRITE_ONCE` removal can permit torn or reordered reads. Time namespace handling must avoid spinning forever on intentionally odd namespace pages.

## Test/Build Signals
Signals include stable clock_gettime under concurrent updates, time namespace tests, and data-race tooling remaining quiet for VVAR sequence access.
