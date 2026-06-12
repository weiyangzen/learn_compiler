# Research: sources/linux/tools/testing/selftests/sched_ext/maybe_null_fail_dsp.bpf.c

## Purpose
Negative BPF verifier fixture that unsafely uses a possibly-null task pointer in dispatch context.

## Important APIs/Data Structures
Defines `maybe_null_running`, `maybe_null_fail_dispatch`, and struct_ops `maybe_null_fail` named `maybe_null_fail_dispatch`.

## Control Flow
The dispatch callback shape is intentionally unsafe for verifier nullability expectations, so loading the skeleton should fail.

## Dependencies
Depends on sched_ext BPF callback type metadata and verifier null checks.

## Integration Points
Consumed by `maybe_null.c`, which treats load failure as a passing negative check.

## Risks
If verifier rules become more permissive or callback annotations change, this file may unexpectedly load.

## Test/Build Signals
Expected signal is load failure, not runtime execution.
