# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/test_bprm_opts.c

## Purpose
This file tests a BPF LSM/binprm hook that sets `bprm->secureexec` based on task local storage. It verifies that secure execution affects environment handling by observing whether Bash sees `TMPDIR`.

## Important APIs/data structures
The generated `bprm_opts` skeleton exposes map `secure_exec_task_map`. `update_storage()` opens a pidfd for the current process with `sys_pidfd_open()` and inserts the desired secureexec value into the task local storage map. `bash_envp` supplies `TMPDIR=shouldnotbeset` to the child exec.

## Control flow
`test_test_bprm_opts()` loads and attaches the skeleton, then calls `run_set_secureexec()` twice: once with `0` and once with `1`. `run_set_secureexec()` forks. The child redirects stdout/stderr to `/dev/null`, updates task storage, and `execle()`s Bash with a command that exits `10` if `TMPDIR` is present and `20` if it is absent. The parent waits and treats exit `10` as success for non-secure execution and exit `20` as success for secure execution.

## Dependencies
The test depends on the BPF program's bprm hook, task local storage, pidfd support, `/bin/bash`, `/dev/null`, `network_helpers.h` for `sys_pidfd_open()`, and `task_local_storage_helpers.h`. It requires the generated `bprm_opts.skel.h`.

## Integration points
It integrates task local storage updates from user space with exec-time BPF policy and dynamic loader/environment secure-exec behavior. The exit status of an actual exec is the end-to-end signal.

## Risks
The test assumes `/bin/bash` exists and implements the used `[[ ... ]]` syntax. Secure-exec environment scrubbing behavior is external to BPF and may differ across runtime environments. The child exits with raw `errno` on setup failures, which the parent reports as a generic mismatch.

## Test/build signals
Passing requires skeleton load/attach, successful pidfd map updates, child execs, and expected exit codes for secureexec off/on. Build requires the bprm skeleton and helper headers.
