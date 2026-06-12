# Research: sources/linux/kernel/trace/synth_event_gen_test.c

## Purpose
Implements a test module for in-kernel synthetic event creation and generation APIs.

## Important APIs/Data Structures
- `test_gen_synth_cmd()` creates `gen_synth_test` with command-building helpers and field additions.
- `test_empty_synth_event()` creates an initially empty synthetic event then adds all fields.
- `test_create_synth_event()` creates `create_synth_test` from a static `synth_field_desc` array.
- `test_add_next_synth_val()`, `test_add_synth_val()`, and `test_trace_synth_event()` exercise positional, named, and vararg tracing paths.
- `synth_event_gen_test_init()` runs the sequence and `synth_event_gen_test_exit()` disables, releases, and deletes all synthetic events.

## Control Flow
- Each create test builds or registers an event, obtains its `trace_event_file`, enables the event, and emits sample values.
- Initialization unwinds earlier events if a later creation step fails, then warns but continues for generation-path test failures.
- Exit disables every synthetic event before returning event-file references and deleting the dynamic events.

## Dependencies
- Depends on module support and `linux/trace_events.h` synthetic event APIs.
- Uses the top-level tracing instance, synthetic event namespace, trace-array enable/disable helpers, and dynamic event deletion.

## Integration Points
- The module is loaded to populate the trace buffer with `create_synth_test`, `empty_synth_test`, and `gen_synth_test` events.
- It validates several kernel-internal synthetic event creation and tracing entry points in one module.

## Risks
- The test uses sample string pointers cast through `u64`, so it is intended for in-kernel synthetic event testing rather than a user ABI.
- Failure cleanup must disable events before deletion or dynamic event removal can fail.
- The module assumes the top-level trace array remains available while event files are held.

## Test/Build Signals
- Build signal is successful compilation with the synthetic event generation test Kconfig enabled.
- Runtime signal is module insertion producing the expected synthetic events in the trace buffer and module removal deleting them without WARNs.
