# Research: sources/linux/tools/perf/scripts/perl/check-perf-trace.pl

## Purpose
`check-perf-trace.pl` is a Perl perf script smoke test for scripting support, event handlers, common context access, flag decoding, symbolic decoding, and unhandled event reporting.

## Important APIs and Data Structures
It defines `trace_begin`, `trace_end`, handlers `irq::softirq_entry` and `kmem::kmalloc`, `print_uncommon`, `print_unhandled`, `trace_unhandled`, and `print_header`. `%unhandled` counts events without explicit handlers.

## Control Flow
Perf script calls lifecycle hooks and event handlers. Handlers print common headers, call XS context helpers through `print_uncommon()`, and format event-specific fields through `symbol_str()` or `flag_str()`. At trace end it prints unhandled counts.

## Dependencies
It depends on `Perf::Trace::Core`, `Perf::Trace::Context`, and `Perf::Trace::Util`, located through `PERF_EXEC_PATH` or a local utility path.

## Integration Points
This script validates the Perl scripting bridge used by generated perf script handlers.

## Risks
It assumes specific tracepoint handlers and metadata are available in the recording. Missing XS context support prevents `common_pc`, `common_flags`, and `common_lock_depth` calls.

## Test and Build Signals
Successful output from this script with expected decoded fields is a strong signal that Perl perf scripting is operational.
