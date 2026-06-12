# Research: sources/linux/tools/testing/selftests/bpf/progs/verifier_jit_inline.c

## Purpose
This small fentry test ensures a helper call that the JIT may inline, `bpf_get_current_task`, remains accepted in a tracing program.

## Important APIs/Data Structures
The program attaches to `fentry/bpf_fentry_test1` and calls `bpf_get_current_task()`. It uses `vmlinux.h`, libbpf helpers, and `bpf_misc.h`.

## Control Flow
The function body calls the helper and returns zero. The verifier and JIT acceptance of the helper call are the tested behavior.

## Dependencies
It depends on fentry support, the `bpf_fentry_test1` BTF target, helper availability, and any JIT inlining support for `bpf_get_current_task`.

## Integration Points
The harness checks `__success` and `__retval(0)`. The test connects tracing attach verification with low-level JIT helper-call handling.

## Risks
If helper availability or fentry target names change, the test can fail before reaching JIT behavior. It is minimal and may not expose all inline helper regressions.

## Test/Build Signals
The only expected signal is successful load and zero return from the fentry program.
