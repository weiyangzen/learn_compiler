# Research: sources/linux/tools/testing/selftests/net/tcp_ao/lib/ftrace-tcp.c

## Purpose

`lib/ftrace-tcp.c` implements TCP-AO-specific ftrace expectation checking. It registers expected TCP hash/AO trace events, parses trace lines emitted by the kernel, matches them against expectations, and reports unexpected or missing events.

## Important APIs and Data Structures

The public APIs are `__trace_event_expect` and `setup_aolib_ftracer`. Internal helpers include `lookup_expected_event`, `check_event_type`, `event_has_flags`, `tracer_ip_split`, `tracer_scan_address`, `tracer_scan_event`, `aolib_tracer_process_event`, `print_match_stats`, `check_free_events`, `setup_tcp_trace_events`, `aolib_tracer_destroy`, and `aolib_tracer_expecting_more`.

Important data structures are `struct expected_trace_point`, containing required type/family/src/dst fields plus optional ports, L3 index, TCP flags, key IDs, MAC length, SNE, and match count, and `struct trace_point`, the parsed representation of one trace line. `trace_event_names[]` maps `enum trace_events` values to kernel tracepoint names.

## Control Flow

Tests call trace expectation wrappers from `aolib.h`, which store expected events unless ftrace is unsupported. `setup_aolib_ftracer` creates a tracer, enables all known TCP trace events with a netns-cookie filter, and starts processing trace lines. Each line is classified, parsed according to event type, filtered by netns cookie, and matched against the expected list. During teardown, unmatched expected events and preserved unexpected trace lines are reported.

## Dependencies

The file depends on `aolib.h`, pthread locking, ftrace support from `ftrace.c`, kernel TCP tracepoint text formats, net namespace cookies, and address-family formatting conventions for IPv4 `addr:port` and IPv6 `[addr]:port`.

## Integration Points

It plugs into the generic ftrace runner through `create_ftracer` and `setup_trace_event`. Individual TCP-AO tests use high-level wrappers such as `trace_ao_event_expect` and `trace_hash_event_expect`, which are implemented by this file's expectation machinery.

## Risks

Trace parsing is tightly coupled to kernel tracepoint string formats; format changes can produce false unexpected-event reports. The expected-event store is process-global and must be freed at tracer teardown. Ftrace is optional, so tests must remain meaningful when this layer only emits skips.

## Test and Build Signals

Build success requires the ftrace library and TCP-AO trace event enum definitions. Runtime success is either an ftrace skip when unsupported, `Trace events matched expectations`, or `No unexpected trace events during the test run`, with no xfail list of unexpected trace lines.
