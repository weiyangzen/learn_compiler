# Research: sources/linux/security/apparmor/include/mount.h

## Purpose
This header declares AppArmor mount mediation APIs and mount-specific permission bits. It covers remount, bind, propagation-type changes, move mount, new mount, unmount, and pivot-root checks.

## Important APIs/data structures
Mount permission bits include `AA_MAY_PIVOTROOT`, `AA_MAY_MOUNT`, `AA_MAY_UMOUNT`, and audit/data continuation bits. `AA_MS_IGNORE_MASK` removes kernel/internal mount flags before policy evaluation. Public functions accept subject credentials, labels, paths, mount flags, device/type names, and mount data as needed.

## Control flow
LSM mount hooks normalize flags, obtain the current label, skip unconfined labels, and dispatch to the specific helper based on mount operation. Each helper performs policy matching and auditing for its operation.

## Dependencies
It depends on Linux fs/path types and AppArmor domain and policy definitions. It uses `struct aa_label`, `struct path`, and `struct vfsmount`.

## Integration points
`lsm.c` calls the declared functions from `sb_mount`, `move_mount`, `sb_umount`, and `sb_pivotroot` hooks. Audit operation strings in `audit.h` identify the mount action. Policy matching uses `policy.h` and permission masks in `perms.h`.

## Risks
Mount flags are overloaded and contain kernel-internal bits, so failing to mask `AA_MS_IGNORE_MASK` can cause policy mismatches. Bind, move, remount, and propagation changes have different path/name semantics that must not be collapsed incorrectly. Mount data matching can be sensitive to continuation flags.

## Test/build signals
Runtime signals include expected denials/audits for mount, bind, remount, move, umount, and pivot-root operations. Build signals are successful compilation of LSM mount hook dispatch and mount mediation implementation.
