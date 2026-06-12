# Research: sources/linux/tools/testing/selftests/bpf/progs/verifier_helper_restricted.c

## Purpose
This file verifies helper restrictions for tracing-related program types. It checks that `bpf_ktime_get_coarse_ns` and `bpf_spin_lock` are rejected in kprobe, tracepoint, perf_event, and raw_tracepoint programs where they are not allowed.

## Important APIs/Data Structures
It defines `struct val` with a `bpf_spin_lock` and an array map `map_spin_lock`. Naked programs call restricted helpers or look up a map value and attempt spin lock operations.

## Control Flow
The coarse-time tests directly call `bpf_ktime_get_coarse_ns` and expect program-type helper validation to reject the load. The spin-lock tests fetch the array element and attempt `bpf_spin_lock`, expecting tracing-program restrictions to reject the helper use.

## Dependencies
It depends on BPF helper allow-list metadata, spin-lock map-value layout rules, and `bpf_misc.h`. It uses multiple tracing-style section names to select program types.

## Integration Points
The verifier harness matches rejection messages for forbidden helper calls and tracing spin-lock use. The map definition supplies a structurally valid lock so the intended failure is program-type restriction, not map layout.

## Risks
If helper allow lists are expanded for tracing programs, expected failures will change. Error messages are also version-sensitive.

## Test/Build Signals
All eight programs are expected to fail verification. The expected diagnostics distinguish helper unavailability from the specific "tracing progs cannot use bpf_spin_lock yet" rule.
