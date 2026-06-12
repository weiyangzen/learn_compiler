# Research: sources/linux/include/uapi/linux/loadpin.h

## Purpose
This header defines the LoadPin LSM userspace ioctl used to configure trusted dm-verity digests for pinned file loading.

## Important APIs/data structures
- `LOADPIN_IOC_MAGIC` is the ioctl magic character.
- `LOADPIN_IOC_SET_TRUSTED_VERITY_DIGESTS` is an `_IOW` command whose argument is an unsigned integer file descriptor.
- The ioctl is issued on the securityfs attribute `loadpin/dm-verity`; the supplied fd is read as ASCII root digests, one digest per line.

## Control flow
Privileged userspace opens the digest-list file, opens the LoadPin securityfs control file, and issues the set-trusted-verity-digests ioctl with the digest-list fd. The LoadPin LSM then trusts matching dm-verity roots when enforcing load pinning.

## Dependencies
The header uses `_IOW` but does not include `linux/ioctl.h`; consumers or including headers must already provide the ioctl encoding macro.

## Integration points
It integrates with the LoadPin LSM, dm-verity-backed filesystems, trusted boot/update tooling, and LSM ID reporting via the broader security API.

## Risks
The interface is security-sensitive: accepting an incorrect digest list can undermine load pinning, while rejecting a valid list can break boot or update flows. The command takes a file descriptor encoded as `unsigned int`, so callers must pass the fd value, not a pointer. Missing `linux/ioctl.h` inclusion can expose include-order fragility in standalone compile tests.

## Test/build signals
Signals include UAPI compile checks, ioctl permission tests, valid/invalid verity digest configuration tests, and LoadPin policy tests that attempt loads before and after configuration.
