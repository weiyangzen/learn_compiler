# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/test_ima.c

## Purpose
This test validates BPF IMA helper behavior for inode/file hashes, freshness after file mutation, kernel-read-file hooks, and denial behavior.

## Important APIs/data structures
It uses the `ima` skeleton, a ring buffer map, BSS switches (`use_ima_file_hash`, `enable_bprm_creds_for_exec`, `enable_kernel_read_file`, `test_deny`, `monitored_pid`), and a fixed `ima_hash_from_bpf[MAX_SAMPLES]` sample buffer populated by `process_sample()`.

## Control flow
`test_test_ima()` opens/loads/attaches the skeleton, creates a temporary measured directory, runs `ima_setup.sh setup`, then executes six scenarios. Child processes run `ima_setup.sh` commands through `_run_measured_process()`. After each scenario the ring buffer is consumed and sample count/hash assertions are made. Cleanup invokes `ima_setup.sh cleanup`, frees the ring buffer, and destroys the skeleton.

## Dependencies
The file depends on `ima.skel.h`, ring buffer libbpf APIs, `fork/exec/wait`, `/tmp`, and the external `ima_setup.sh` script. It assumes kernel IMA configuration and permissions sufficient for policy and binary mutation operations.

## Integration points
It integrates BPF LSM/IMA hooks, userspace helper script state, and ring buffer delivery into the selftest runner through `test_test_ima()`.

## Risks
The test is highly environment sensitive: missing IMA support, script failure, policy restrictions, or different freshness semantics alter sample counts. The code accepts either one or two samples for one kernel-history-dependent case.

## Test/build signals
Pass requires skeleton load/attach, setup script success, expected ring buffer sample counts, nonzero hashes, expected equality/inequality against the saved `/bin/true` digest, and cleanup script execution.
