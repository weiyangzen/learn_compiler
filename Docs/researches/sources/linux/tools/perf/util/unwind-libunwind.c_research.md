# Research: sources/linux/tools/perf/util/unwind-libunwind.c

## Purpose
Dispatches generic unwind operations to the active architecture/libunwind backend.

## Important APIs/Data Structures
- Primary symbols visible in this file: unwind_libunwind_ops, dso_type, dso, machine, thread, perf_sample, unwind__prepare_access(), unwind__flush_access(), unwind__finish_access(), unwind__get_entries().
- The file's public surface should be interpreted together with the companion header or implementation in this same work item when one exists.

## Control Flow
prepare_access selects local or arch-specific ops from the map/thread context, then flush/finish/get_entries delegate through the selected operation table.

## Dependencies
- Direct includes observed in the file: "unwind.h", "dso.h", "map.h", "thread.h", "session.h", "debug.h", "env.h", "callchain.h".
- The report intentionally treats those include names as dependency signals only; it does not rely on unlisted source files for behavioral claims.

## Integration Points
Connects generic thread/map code to local, x86_32, arm64, or other libunwind backends.

## Risks
Missing weak backend symbols or wrong architecture selection results in no unwinding; initialized flags control repeated preparation.

## Test/Build Signals
- Build libunwind configurations for supported architectures and verify prepare/flush/finish/get_entries delegation.
- Observed build gates or weak hooks: __weak symbol fallback.
