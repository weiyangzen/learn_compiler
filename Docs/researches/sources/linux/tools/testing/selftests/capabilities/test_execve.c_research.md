# Research: sources/linux/tools/testing/selftests/capabilities/test_execve.c

## Purpose
This selftest validates Linux capability behavior across `execve`, user namespaces, file capabilities, inheritable/permitted/effective sets, and ambient capabilities. It executes a helper to verify the post-exec capability state.

## Important APIs/data structures
- Globals track error count and the main process PID for result accounting.
- Helpers include file-writing wrappers for `/proc` setup, `create_and_enter_ns`, `chdir_to_tmpfs`, `copy_fromat_to`, `fork_wait`, `exec_other_validate_cap`, `exec_validate_cap`, `do_tests`, and `main`.
- Uses libcap-ng to set and inspect capabilities, namespace syscalls, tmpfs staging, xattrs/file capabilities, and helper execution.
- Invokes `validate_cap` with expected effective/permitted/inheritable/ambient booleans.

## Control flow
`main` locates its helper and invokes `do_tests`. The test creates or enters a user namespace, maps IDs, stages binaries on tmpfs, applies capability states/file caps, forks child scenarios, execs the validation helper, and waits for expected pass/fail status. Each scenario checks how capability sets transform through exec.

## Dependencies
The test depends on user namespace support, writable `/proc/self/{uid,gid}_map` paths, tmpfs, file capability/xattr support, libcap-ng, and privileges or kernel settings that permit namespace creation and capability manipulation.

## Integration points
It is the main capabilities kselftest binary built with `validate_cap`. It exercises kernel exec credential transitions and capability rules from userspace.

## Risks
- User namespace restrictions on the host can cause skips or failures unrelated to exec capability logic.
- Filesystem support for file capabilities is required for some scenarios.
- Capability state is security-sensitive; helper invocation and staged files must remain controlled.

## Test/build signals
Build signal is successful link with libcap-ng and creation of helper/test binaries. Runtime signal is all planned exec capability scenarios reporting no accumulated errors, with skips only for unsupported namespace/filesystem prerequisites.
