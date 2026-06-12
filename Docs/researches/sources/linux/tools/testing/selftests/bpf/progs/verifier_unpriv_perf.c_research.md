# Research: sources/linux/tools/testing/selftests/bpf/progs/verifier_unpriv_perf.c

## Purpose
This is a single verifier regression test for unprivileged spill/fill handling in `perf_event` programs. It checks that one load instruction cannot safely consume values that may be either a frame-derived pointer or a perf-event context pointer.

## Important APIs/Data Structures
The program uses `struct bpf_perf_event_data` from `vmlinux.h`, specifically the `sample_period` field. It is declared as a naked assembly program with `__failure` and an expected verifier message, `same insn cannot be used with different pointers`.

## Control Flow
The program reserves a stack slot, conditionally stores either a stack-relative pointer or the context pointer into that slot, reloads the value, and then dereferences `sample_period`. The merge point intentionally creates incompatible pointer provenance for the same `ldx` instruction.

## Dependencies
It depends on `vmlinux.h`, libbpf helpers, `bpf_misc.h`, and verifier support for `SEC("perf_event")`. Field offsets are computed with `offsetof(struct bpf_perf_event_data, sample_period)`.

## Integration Points
The verifier selftest runner treats this as one annotated program inside the generated skeleton. Its only integration contract is the expected verifier rejection and diagnostic string.

## Risks
The test is sensitive to verifier wording and to how pointer identity is tracked through stack spills. Any legitimate relaxation in pointer merge logic would need a corresponding test expectation update.

## Test/Build Signals
The expected signal is compile success followed by BPF load failure with the annotated verifier message. A load success would indicate a missed pointer-provenance rejection.
