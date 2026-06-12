# Research: sources/linux/tools/testing/selftests/drivers/net/lib/py/remote_netns.py

## Purpose
This backend implements a remote endpoint as a local Linux network namespace. It is used by netdevsim-based local tests to run commands on the peer side without SSH.

## Important APIs and Data Structures
`Remote` stores the namespace name and a source directory path. `cmd()` returns a `subprocess.Popen` running `ip netns exec <name> bash -c <command>`. `deploy()` returns absolute paths unchanged or resolves relative paths against the test directory.

## Control Flow
The backend has no setup beyond storing constructor arguments. Commands are launched synchronously from the caller perspective as subprocess objects; lifecycle handling is delegated to the generic command wrapper.

## Dependencies
It depends on `ip netns exec`, `bash`, and the namespace already existing. The namespace is created by `NetDrvEpEnv.create_local()`.

## Integration Points
`remote.py` instantiates this backend when `REMOTE_TYPE=netns` or when `NetDrvEpEnv` creates a local netdevsim topology. Tests use it transparently through `cmd(..., host=cfg.remote)`.

## Risks
There is no cleanup in this backend because namespace ownership belongs to the environment. Relative deployment does not copy files, so helpers must already be visible on the local filesystem.

## Test and Build Signals
Successful command execution through the generic wrapper confirms the backend works. Failures are command exit errors or missing namespace errors surfaced by callers.
