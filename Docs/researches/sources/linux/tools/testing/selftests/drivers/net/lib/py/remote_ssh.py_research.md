# Research: sources/linux/tools/testing/selftests/drivers/net/lib/py/remote_ssh.py

## Purpose
This backend implements a remote endpoint over SSH for hardware NIC tests with a separate peer host. It can run commands remotely and copy helper binaries to a temporary directory.

## Important APIs and Data Structures
`Remote` stores the SSH target name, local source directory, and lazily created remote temporary directory. `cmd()` launches `ssh -q <name> <command>`. `deploy()` creates a remote temp directory, generates a random filename, resolves relative local paths, and copies the file with `scp`.

## Control Flow
The first deployment creates `/tmp/<random>` on the remote host. Each deploy copies the requested artifact to a random file under that directory and returns the remote path. `__del__()` removes the temp directory through the command wrapper if it was created.

## Dependencies
The backend depends on passwordless or otherwise noninteractive SSH/SCP, remote shell compatibility, remote `/tmp`, and the shared command wrapper for cleanup and directory creation.

## Integration Points
`NetDrvEpEnv` selects this backend through environment variables. Tests such as `nk_qlease.py` use `cfg.remote.deploy()` to make local helper binaries available on the remote endpoint.

## Risks
Random names are short and not cryptographically protected, though the test context is controlled. Cleanup in `__del__()` is best-effort. SSH command quoting is delegated to the caller because commands are passed as a single string to ssh.

## Test and Build Signals
Success is visible as remote command execution and deployed helper paths usable by tests. Failures are SSH/SCP command errors surfaced through the wrapper.
