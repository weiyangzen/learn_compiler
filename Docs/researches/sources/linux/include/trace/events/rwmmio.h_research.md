# Research: sources/linux/include/trace/events/rwmmio.h

## Purpose
Defines the `rwmmio` trace system for memory-mapped I/O read/write and post-read/post-write observations.

## Important APIs/Data Structures
`rwmmio_rw_template` backs `rwmmio_write` and `rwmmio_post_write`; standalone `rwmmio_read` and `rwmmio_post_read` record address, value, width, caller, and related MMIO access fields.

## Control Flow
MMIO instrumentation emits pre/post events around reads and writes. Trace assignments snapshot target address, access width, value, and caller address so ordering and returned values can be reconstructed.

## Dependencies
Includes `linux/tracepoint.h`.

## Integration Points
Low-level I/O debugging can enable these events to diagnose driver register access sequences without adding per-driver logs.

## Risks
MMIO tracing can be extremely high volume and can expose hardware register addresses and values. Instrumentation around low-level accesses may perturb timing-sensitive devices. Caller addresses require symbolization.

## Test/Build Signals
Build validates the trace definitions. Runtime signals are read/write and post-read/post-write pairs with matching addresses and widths during instrumented device driver activity.
