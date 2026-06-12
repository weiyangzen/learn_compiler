# Research: sources/linux/fs/ceph/Kconfig

## Purpose
This Kconfig file declares build-time options for the Ceph filesystem client and selected optional features such as FS-Cache integration, POSIX ACLs, and security labels.

## Important APIs and Data Structures
The file defines configuration symbols rather than C APIs. `CEPH_FS` is the main tristate. `CEPH_FSCACHE` enables persistent read-only local caching through FS-Cache. `CEPH_FS_POSIX_ACL` enables ACL support and selects `FS_POSIX_ACL`. `CEPH_FS_SECURITY_LABEL` enables security-label xattr handling when security support is present.

## Control Flow
`CEPH_FS` depends on `INET`, selects `CEPH_LIB`, `NETFS_SUPPORT`, and conditionally `FS_ENCRYPTION_ALGS`. `CEPH_FSCACHE` is nested under `if CEPH_FS` and has a dependency that enforces compatible built-in/module relationships between Ceph and FS-Cache. ACL and security-label options depend on `CEPH_FS`, with security labels also depending on `SECURITY`.

## Dependencies
Ceph depends on networking, the common Ceph library, netfs support, and optional encryption algorithms. Feature options bring in FS-Cache, POSIX ACL infrastructure, and security-module support.

## Integration Points
This file controls entries in `fs/ceph/Makefile`: `CEPH_FSCACHE` adds `cache.o`, `CEPH_FS_POSIX_ACL` adds `acl.o`, and `FS_ENCRYPTION` adds `crypto.o`. The ACL symbol directly controls compilation of the listed `acl.c` file.

## Risks
The `CEPH_FSCACHE` dependency is sensitive to module versus built-in combinations. Enabling ACLs without expected server-side xattr behavior would compile the code but may still fail at runtime through Ceph MDS operations. Security-label support depends on LSM configuration.

## Test and Build Signals
Build signals include successful `CEPH_FS=m` and `CEPH_FS=y` combinations, plus ACL and FS-Cache feature matrices. Runtime signals include successful Ceph mounts, visible POSIX ACL xattr behavior when `CEPH_FS_POSIX_ACL` is enabled, and no unresolved dependency warnings from Kconfig.
