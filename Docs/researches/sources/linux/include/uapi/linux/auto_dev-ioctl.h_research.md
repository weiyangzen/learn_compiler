# Research: sources/linux/include/uapi/linux/auto_dev-ioctl.h

## Purpose
`auto_dev-ioctl.h` defines the `/dev/autofs` device ioctl ABI used by automount daemons to manage autofs mounts without relying solely on per-mount pipe protocols.

## Important APIs/Data Structures
The header defines version constants, `AUTOFS_DEVICE_NAME`, `AUTOFS_DEV_IOCTL_SIZE`, argument structures for protocol version, open mount, ready/fail tokens, pipe fd, timeout, requester, expire, askumount, and mountpoint checks, plus the central `struct autofs_dev_ioctl`. That structure carries version fields, size, ioctl command, device fd, ioctlfd, path length, a union of command arguments, and variable path data. Ioctls include version, protover, protosubver, open/close mount, ready, fail, setpipefd, catatonic, timeout, requester, expire, askumount, and ismountpoint.

## Control Flow
An automount daemon opens `/dev/autofs`, initializes `autofs_dev_ioctl` with size/version/path and command-specific arguments, and issues ioctls to open a managed mount, respond to wait tokens, set communication pipes, expire entries, query requesters, and test mountpoint status.

## Dependencies
The header includes `linux/auto_fs.h` for protocol definitions and `linux/string.h` for inline initializer support.

## Integration Points
It integrates the autofs kernel filesystem with automount daemons and mount namespace aware tooling.

## Risks
The structure uses a variable trailing path and explicit size field, so callers must allocate and initialize it correctly. Token handling must match pending mount/expire requests or daemons can leave lookups blocked.

## Test/Build Signals
Signals include autofs daemon build tests, ioctl size/version validation, openmount/closemount lifecycle tests, ready/fail token tests, expire/requester/askumount scenarios, and malformed path-length negative tests.
