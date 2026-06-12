# Research: sources/linux/tools/perf/util/tsc.h

## Purpose
Declares perf_tsc_conversion and TSC/time conversion APIs.

## Important APIs/Data Structures
- Primary symbols visible in this file: perf_tsc_conversion, perf_event_mmap_page, perf_read_tsc_conversion(), perf_time_to_tsc(), tsc_to_perf_time(), rdtsc(), arch_get_tsc_freq(), perf_event__fprintf_time_conv().
- The file's public surface should be interpreted together with the companion header or implementation in this same work item when one exists.

## Control Flow
Callers read conversion data from perf_event_mmap_page, convert timestamps, synthesize/print records, or call architecture-provided cycle/frequency helpers.

## Dependencies
- Direct includes observed in the file: <linux/types.h>, "event.h".
- The report intentionally treats those include names as dependency signals only; it does not rely on unlisted source files for behavioral claims.

## Integration Points
Connects event metadata, synthetic events, and architecture timing support.

## Risks
Consumers must check capability flags and errors before trusting conversion fields.

## Test/Build Signals
- Compile arch implementations and test conversions with cap_user_time_short enabled and disabled.
- Review build matrix coverage because this file contains preprocessor-gated paths.
