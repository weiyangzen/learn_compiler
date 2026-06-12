# Research: sources/linux/fs/coda/pioctl.c

## Purpose
This file implements the special Coda pioctl file and inode operations. A pioctl lets userspace issue Coda-specific ioctls against a path, then forwards the request to Venus with the target object's Coda FID.

## Important APIs/Data Structures
- `coda_ioctl_inode_operations` permits non-exec access and delegates setattr to `coda_setattr()`.
- `coda_ioctl_operations` exposes `.unlocked_ioctl = coda_pioctl`.
- `struct PioctlData` carries userspace path, follow flag, and in/out buffers for the Venus operation.

## Control Flow
`coda_pioctl()` copies `PioctlData` from the ioctl argument, resolves `data.path` relative to `AT_FDCWD` using `LOOKUP_FOLLOW` when requested, and verifies that the resolved inode belongs to the same Coda superblock as the pioctl inode. It then extracts `struct coda_inode_info` from the target inode and calls `venus_pioctl()` with the target FID, ioctl command, and data buffers. The resolved path is always released before return.

## Dependencies
The file depends on Linux path lookup, user-copy helpers, Coda protocol types, Coda inode conversion macros, and the `venus_pioctl()` upcall implementation in `upcall.c`.

## Integration Points
The operations are attached to the Coda control inode created elsewhere in the Coda filesystem. `venus_pioctl()` integrates the ioctl with Venus and copies input/output payloads across the kernel/userspace boundary.

## Risks
Path resolution uses a userspace pointer contained in the ioctl payload, so malformed data must be rejected cleanly. The same-superblock check prevents pioctl requests from targeting non-Coda or different-Coda files. Permission is intentionally narrow: execute is denied by `coda_ioctl_permission()`, but ioctl semantics rely on Venus enforcing higher-level policy.

## Test/Build Signals
Builds require Coda enabled. Runtime validation should cover pioctl against a valid Coda path, non-Coda path rejection with `-EINVAL`, invalid user buffers, and follow versus no-follow path behavior.
