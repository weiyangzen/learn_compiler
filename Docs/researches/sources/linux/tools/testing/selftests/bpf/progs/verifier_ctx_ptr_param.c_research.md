# Research: sources/linux/tools/testing/selftests/bpf/progs/verifier_ctx_ptr_param.c

## Purpose
This file verifies fentry/fexit context parameter inference for pointer-to-pointer arguments. It ensures `void **`, `void ***`, and `struct file **` parameters are treated as scalars rather than trusted kernel pointers.

## Important APIs/Data Structures
The tests are naked assembly programs attached to `bpf_fentry_test_ppvoid`, `bpf_fentry_test_pppvoid`, `bpf_fentry_test_ppfile`, and `bpf_fexit_test_ret_ppfile`. They use log-level assertions to inspect inferred register types.

## Control Flow
Each program simply returns zero after the verifier has materialized the tracing context arguments. The meaningful behavior is at load time: logs must show `R1=ctx()` and `R2=scalar()` for the pointer-to-pointer parameter slot.

## Dependencies
It depends on BPF tracing context support, libbpf tracing helpers, and `bpf_misc.h` annotations. It also depends on the BTF signatures of the `bpf_fentry_test_*` and `bpf_fexit_test_*` kernel test functions.

## Integration Points
The selftest harness validates log contents through `__log_level(2)` and `__msg`. These programs integrate with fentry/fexit verifier argument decoding rather than runtime helper behavior.

## Risks
Changes in BTF function prototypes or verifier log formatting can break the test. Treating pointer-to-pointer arguments as stronger pointer types would create unsafe dereference assumptions, so this is a security-sensitive type inference check.

## Test/Build Signals
All four programs are expected to load successfully and return zero while emitting log records that classify the second visible argument as scalar.
