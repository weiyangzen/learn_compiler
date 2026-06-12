# Research: sources/linux/tools/perf/util/unwind-libdw.h

## Purpose
Declares libdw-specific unwind_info and Dwfl invalidation hook under HAVE_LIBDW_SUPPORT.

## Important APIs/Data Structures
- Primary symbols visible in this file: machine, perf_sample, thread, unwind_info, unwind_entry, libdw__invalidate_dwfl().
- The file's public surface should be interpreted together with the companion header or implementation in this same work item when one exists.

## Control Flow
The libdw implementation fills unwind_info with sample/thread/machine/callback state and invalidates cached Dwfl data when maps change.

## Dependencies
- Direct includes observed in the file: <stdint.h>, "unwind.h".
- The report intentionally treats those include names as dependency signals only; it does not rely on unlisted source files for behavioral claims.

## Integration Points
Included by libdw unwinding and map invalidation paths.

## Risks
Flexible-array entries require correct allocation sizing; stale Dwfl pointers after map changes can misresolve frames.

## Test/Build Signals
- Compile libdw-enabled builds and verify map changes flush cached unwind state.
- Review build matrix coverage because this file contains preprocessor-gated paths.
- Observed build gates or weak hooks: HAVE_LIBDW_SUPPORT.
