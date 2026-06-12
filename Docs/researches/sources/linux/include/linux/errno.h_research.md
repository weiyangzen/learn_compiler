# Research: sources/linux/include/linux/errno.h

## Purpose
Extends UAPI errno definitions with kernel-internal error and restart codes that must not be exposed directly to userspace.

## Important APIs/Data Structures
Defines `ERESTARTSYS`, `ERESTARTNOINTR`, `ERESTARTNOHAND`, `ENOIOCTLCMD`, `ERESTART_RESTARTBLOCK`, `EPROBE_DEFER`, `EOPENSTALE`, `ENOPARAM`, and NFS protocol-specific errors such as `EBADHANDLE`, `ENOTSYNC`, `EBADCOOKIE`, `ENOTSUPP`, `ETOOSMALL`, `ESERVERFAULT`, `EBADTYPE`, `EJUKEBOX`, `EIOCBQUEUED`, `ERECALLCONFLICT`, and `ENOGRACE`.

## Control Flow
Syscall and VFS paths may return internal restart codes while signal state is pending; final return-to-user logic converts/restarts so user programs do not see them. Driver probe code uses `EPROBE_DEFER` to request retry.

## Dependencies
Includes `uapi/linux/errno.h`.

## Integration Points
Used by syscall restart logic, ioctl dispatch, driver core probing, VFS/NFS, and asynchronous I/O.

## Risks
Internal restart codes must not leak to userspace as final syscall results. Some codes are protocol-specific and should not be reused casually.

## Test/Build Signals
Signals include syscall restart tests with signals, deferred probe behavior, ioctl unknown-command paths, and NFS error mapping tests.
