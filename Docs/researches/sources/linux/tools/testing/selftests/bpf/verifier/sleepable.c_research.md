# Research: sources/linux/tools/testing/selftests/bpf/verifier/sleepable.c

## Purpose
This verifier fixture checks which BPF program categories are allowed to use `BPF_F_SLEEPABLE`. It documents positive coverage for tracing, LSM, iterator, and uprobe-style programs and a negative raw tracepoint case.

## Important APIs/data structures
- Verifier descriptors use `.prog_type`, `.expected_attach_type`, `.kfunc`, `.flags = BPF_F_SLEEPABLE`, `.runs = -1`, `.result`, and `.errstr`.
- Program bodies are minimal `r0 = 0; exit` sequences, isolating sleepable eligibility from program logic.
- Attach types include `BPF_TRACE_FENTRY`, `BPF_MODIFY_RETURN`, `BPF_TRACE_ITER`, `BPF_LSM_MAC`, and `BPF_TRACE_RAW_TP`.

## Control flow
The harness loads each minimal program with the sleepable flag and the requested attach metadata. Accepting cases should pass verifier admission without runtime execution. The raw tracepoint case should fail during verifier/load checks with the expected eligibility error.

## Dependencies
The file depends on verifier policy for sleepable program flags, kernel BTF/kfunc names such as `bpf_fentry_test1` and `task`, and harness support for attach-type-specific test setup.

## Integration points
It sits in the verifier corpus as a policy regression test. It connects to tracing, LSM, iterator, kprobe/uprobe, and struct-ops sleepability rules enforced by program-load validation.

## Risks
- The second descriptor is named `sleepable fexit accept` but uses `BPF_TRACE_FENTRY`, so readers should verify whether that reflects a local convention or a fixture typo before using it as documentation.
- The reject case depends on a precise error string.
- New sleepable-capable program kinds require updating the expected wording and coverage.

## Test/build signals
Build signal is successful verifier fixture compilation. Runtime signal is acceptance of all listed supported sleepable attach kinds and rejection of raw tracepoint sleepability with the configured message.
