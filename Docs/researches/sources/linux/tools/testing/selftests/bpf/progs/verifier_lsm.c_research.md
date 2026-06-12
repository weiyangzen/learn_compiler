# Research: sources/linux/tools/testing/selftests/bpf/progs/verifier_lsm.c

## Purpose
This file verifies BPF LSM return-value constraints, disabled-hook handling, and nullable trusted-pointer checks. It covers errno-style hooks, boolean hooks, void hooks, explicitly disabled hooks, and `mmap_file` nullable `struct file *` access.

## Important APIs/Data Structures
The file includes `vmlinux.h`, `bpf_helpers.h`, `bpf_tracing.h`, and `bpf_misc.h`. It uses `SEC("lsm/...")`, `BPF_PROG`, and naked inline assembly. Key data types are LSM hook contexts and `struct file *` passed to `bpf_lsm_mmap_file`.

## Control Flow
The return-value tests simply set `R0` to constants or use negation paths and exit. Error-return hooks must stay in `[-4095, 0]`, boolean hooks must stay in `[0, 1]`, and void hooks accept arbitrary `R0` because the return is ignored. Disabled-hook cases attempt to attach to hooks such as `getprocattr`, `setprocattr`, and `ismaclabel`. The final two programs dereference `file->f_mode` with and without a null check.

## Dependencies
The tests depend on BTF-described LSM hook metadata, verifier return-range enforcement, disabled-hook policy, and trusted nullable pointer modeling for LSM contexts.

## Integration Points
The selftest harness loads these as LSM programs and validates expected verifier results. `BPF_PROG` wrappers integrate C-visible hook arguments with libbpf's tracing ABI handling.

## Risks
LSM hook signatures and disabled-hook lists can change across kernels. Return-range diagnostics are precise, so changes in verifier range formatting may require updating expected messages.

## Test/Build Signals
Important signals are successful loads for valid errno, bool, and void returns; failures for `smin/smax should have been in` diagnostics; `points to disabled hook`; and `R1 invalid mem access 'trusted_ptr_or_null_'` for missing null checks.
