# Research: sources/linux/tools/perf/util/tsc.c

## Purpose
Converts between perf time and TSC cycles, reads conversion parameters from mmap metadata, and synthesizes TIME_CONV records.

## Important APIs/Data Structures
- Primary symbols visible in this file: perf_tsc_conversion, machine, perf_event, perf_record_time_conv, perf_time_to_tsc(), tsc_to_perf_time(), perf_read_tsc_conversion(), perf_event__synth_time_conv(), process(), rdtsc(), perf_event__fprintf_time_conv().
- The file's public surface should be interpreted together with the companion header or implementation in this same work item when one exists.

## Control Flow
A seqlock-style read snapshots perf_event_mmap_page timing fields, conversion routines apply mult/shift/zero math, and synth emits a PERF_RECORD_TIME_CONV event when supported.

## Dependencies
- Direct includes observed in the file: <errno.h>, <inttypes.h>, <string.h>, <linux/compiler.h>, <linux/perf_event.h>, <linux/stddef.h>, <linux/types.h>, <asm/barrier.h>, "event.h", "synthetic-events.h", "debug.h", "tsc.h".
- The report intentionally treats those include names as dependency signals only; it does not rely on unlisted source files for behavioral claims.

## Integration Points
Used by perf.data synthesis/printing, tool PMU TSC frequency support, and architectures that provide rdtsc/arch_get_tsc_freq.

## Risks
Seqlock retry limits, cap_user_time_zero/short semantics, arithmetic overflow, and weak rdtsc fallback can produce wrong timestamps.

## Test/Build Signals
- Run on x86 with cap_user_time_zero, validate round-trip ns/cycle conversion, and read old/new TIME_CONV record sizes.
- Observed build gates or weak hooks: __weak symbol fallback.
