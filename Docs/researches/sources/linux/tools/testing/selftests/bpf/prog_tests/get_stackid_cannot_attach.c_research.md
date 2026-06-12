# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/get_stackid_cannot_attach.c

## Purpose
Checks that a perf-event BPF program using stack build IDs cannot attach to perf events lacking required callchain sampling, and can attach when callchains are present.

## Important APIs/Data Structures
Uses `test_stacktrace_build_id.skel.h`, `struct perf_event_attr`, `bpf_program__set_type()`, `bpf_program__attach_perf_event()`, and hardware CPU-cycle perf events with branch stack options.

## Control Flow
The skeleton is opened, `oncpu` is forced to `BPF_PROG_TYPE_PERF_EVENT`, and loaded. The test opens a precise hardware perf event without `PERF_SAMPLE_CALLCHAIN` and expects attach failure, adds callchain and expects attach success, then sets `exclude_callchain_kernel` and expects attach failure.

## Dependencies
Requires hardware perf events with `precise_ip`, perf branch stack support, and generated stacktrace build-id skeleton. Unsupported hardware is skipped for selected errors.

## Integration Points
Exercises verifier/runtime attach checks between BPF stack helpers and perf event sample configuration.

## Risks
Hardware PMU availability and precise IP support are platform-dependent. The same `perf_event_attr` is mutated between phases, so expected sample bits must remain intentional.

## Test/Build Signals
Passing signals include skeleton load, expected attach failure without callchain, successful attach with callchain, and expected failure when kernel callchains are excluded.
