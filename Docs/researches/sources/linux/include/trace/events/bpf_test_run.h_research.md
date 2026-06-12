# Research: sources/linux/include/trace/events/bpf_test_run.h

## Purpose
This header defines tracepoints used by BPF test-run infrastructure. It provides a trigger event and a finish event that can optionally be writable for BPF programs.

## Important APIs/Data Structures
`bpf_trigger_tp` records an integer nonce. The `bpf_test_finish` event class records an integer error value through an `int *` argument. `BPF_TEST_RUN_DEFINE_EVENT` expands to `DEFINE_EVENT_WRITABLE()` when available, otherwise to regular `DEFINE_EVENT()`.

## Control Flow
Test code emits `bpf_trigger_tp` to create a tracepoint invocation with a nonce. Finish paths pass an error pointer, and the tracepoint snapshots `*err`. In writable builds, BPF can be allowed to modify the error-sized payload according to the provided size.

## Dependencies
It includes `linux/tracepoint.h` and depends on the trace event framework optionally defining `DEFINE_EVENT_WRITABLE`.

## Integration Points
BPF selftests and test-run code use the generated `bpf_test_run:*` events to validate tracepoint attachment and writable tracepoint behavior.

## Risks
`bpf_test_finish` dereferences the passed error pointer, so it must not be NULL. Writable support changes semantics for attached BPF programs and needs careful ABI sizing.

## Test/Build Signals
Signals include successful expansion both with and without `DEFINE_EVENT_WRITABLE`, visible `bpf_trigger_tp` and `bpf_test_finish` format files, and BPF test runs observing or mutating the finish error as expected.
