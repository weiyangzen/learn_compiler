# Research: sources/linux/tools/testing/selftests/bpf/verifier/scale.c

## Purpose
This small verifier fixture contributes scale-test descriptors that stress verifier capacity using a fill helper instead of hand-written instructions. It checks that generated large programs are accepted and return expected values.

## Important APIs/data structures
- Two verifier descriptors named `scale: scale test 1` and `scale: scale test 2`.
- `.fill_helper = bpf_fill_scale` delegates instruction generation to shared harness code.
- `.prog_type = BPF_PROG_TYPE_SCHED_CLS`, `.result = ACCEPT`, and `.retval` encode the expected load/run behavior.

## Control flow
There is no local executable control flow. The verifier harness invokes `bpf_fill_scale` to populate `.insns`/`.data`, loads each generated scheduler-classifier program, and checks that the verifier accepts it and that execution returns the descriptor-specific value.

## Dependencies
This file depends on the verifier harness definition of `bpf_fill_scale`, generated program layout conventions, BPF classifier program support, and harness execution support for return-value checks.

## Integration points
It integrates with the verifier scalability suite rather than with standalone userspace binaries. The value is in exercising verifier state and instruction-count behavior through generated programs while keeping the fixture itself minimal.

## Risks
- Most behavior is hidden in `bpf_fill_scale`, so the local file does not document the generated program shape.
- Changes to classifier program setup or helper fill behavior can change what these tests actually cover.
- A regression could be masked if generated programs remain accepted but no longer stress the intended verifier paths.

## Test/build signals
Build signal is inclusion in the verifier test binary. Runtime signal is acceptance of both generated programs and observed return values `1` and `2`.
