# Research: sources/linux/tools/perf/scripts/python/bin/stackcollapse-record

## Purpose

`stackcollapse-record` records generic perf samples for later collapsed-stack reporting.

## Important APIs/Data Structures

It is a shell wrapper around `perf record "$@"`. Comments explain that `stackcollapse.py` can handle multiple sample types, including tracepoints.

## Control Flow

All user arguments are forwarded to `perf record`.

## Dependencies

It depends on `/bin/sh` and the `perf` executable.

## Integration Points

It pairs with `stackcollapse-report`, which runs `stackcollapse.py` through `perf script`.

## Risks

The wrapper does not force call-chain recording; users must pass suitable `perf record` options if stack output is desired.

## Test/Build Signals

Run with desired events and confirm `perf.data` is produced. For stack reports, verify samples contain call chains.
