# Research: sources/linux/tools/perf/scripts/perl/Perf-Trace-Util/lib/Perf/Trace/Context.pm

## Purpose
`Context.pm` is the Perl module wrapper for the perf trace context XS extension.

## Important APIs and Data Structures
It exports `common_pc`, `common_flags`, and `common_lock_depth`, sets `$VERSION` to `0.01`, and loads the compiled extension through `XSLoader`.

## Control Flow
At import time, Perl processes exporter metadata and loads `Perf::Trace::Context` with the declared version. Scripts then call exported functions directly.

## Dependencies
It depends on Perl `Exporter`, `XSLoader`, and the compiled `Context` extension.

## Integration Points
Perl perf scripts import this module to fetch common trace fields from the opaque context pointer passed to event handlers.

## Risks
If the XS extension is not built or cannot be found in `@INC`, imports fail. Exported names must stay synchronized with `Context.c` registrations.

## Test and Build Signals
`perl -MPerf::Trace::Context -e 1` in a configured library path tests loadability. `check-perf-trace.pl` exercises runtime calls.
