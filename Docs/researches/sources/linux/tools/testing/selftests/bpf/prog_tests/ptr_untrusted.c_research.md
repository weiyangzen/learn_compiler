# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/ptr_untrusted.c

## Purpose
This serialized test validates a scenario where an LSM BPF program observes state caused by a raw tracepoint attachment and handles an untrusted pointer-derived tracepoint name safely.

## Important APIs/data structures
- `TP_NAME` is the raw tracepoint name `sched_switch`.
- `serial_test_ptr_untrusted()` loads `test_ptr_untrusted.skel.h` and attaches two programs from it.
- `skel->links.lsm_run` is attached with `bpf_program__attach_lsm()`.
- `skel->links.raw_tp_run` is attached with `bpf_program__attach_raw_tracepoint()`.
- `skel->bss->tp_name` is the BPF-side output buffer compared against `TP_NAME`.

## Control flow
The test opens and loads the skeleton, first attaches the LSM program, then attaches the raw tracepoint program to `sched_switch`. The raw tracepoint attachment is expected to trigger the LSM program. After both attaches, the harness compares the BPF-populated `tp_name` string to `sched_switch` and destroys the skeleton.

## Dependencies
Requires generated `test_ptr_untrusted` skeleton, LSM BPF attach support, raw tracepoint attach support for `sched_switch`, and string comparison support in userspace.

## Integration points
This test coordinates two BPF attachment types: LSM and raw tracepoint. The user-space observable contract is that the LSM-side logic stores the tracepoint name in BSS for verification.

## Risks
The test is serialized because LSM/raw tracepoint attach side effects are global enough to avoid parallel assumptions. If LSM BPF is disabled, attach will fail. The string comparison uses `strlen(TP_NAME)`, so it checks the expected prefix rather than requiring a trailing NUL match.

## Test/build signals
Pass requires skeleton load, LSM attach, raw tracepoint attach, and `strncmp(skel->bss->tp_name, "sched_switch", strlen("sched_switch")) == 0`.
