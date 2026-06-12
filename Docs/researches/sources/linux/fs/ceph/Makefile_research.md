# Research: sources/linux/fs/ceph/Makefile

## Purpose
This Makefile defines how the Ceph filesystem client object is built. It assembles the core CephFS sources into `ceph.o` and conditionally includes caching, ACL, and encryption support.

## Important APIs and Data Structures
The relevant build variables are `obj-$(CONFIG_CEPH_FS)`, `ceph-y`, and feature-specific `ceph-$(CONFIG_...)` additions. There are no runtime structures in this file, but the object list determines which source files are linked into the Ceph filesystem module or built-in object.

## Control Flow
When `CONFIG_CEPH_FS` is enabled, Kbuild builds `ceph.o`. The base object list includes superblock, inode, directory, file, locks, address-space, ioctl, export, capabilities, snapshots, xattr, quota, I/O, MDS client, map, strings, fragmentation, debugfs, util, metrics, and subvolume metrics files. `cache.o` is added for `CONFIG_CEPH_FSCACHE`, `acl.o` for `CONFIG_CEPH_FS_POSIX_ACL`, and `crypto.o` for `CONFIG_FS_ENCRYPTION`.

## Dependencies
Feature dependencies are declared in `Kconfig`; this Makefile assumes those symbols are valid. The listed `acl.c` file is present only when POSIX ACL support is configured.

## Integration Points
The Makefile integrates CephFS with Kbuild and controls whether the ACL implementation researched here becomes part of the final Ceph filesystem object. It also ties optional FS-Cache and encryption support into the same module image.

## Risks
Object list drift can produce missing symbols or disabled functionality. Conditional additions must remain aligned with Kconfig and with internal declarations in Ceph headers. Since `acl.o` depends on POSIX ACL helpers, compiling it without `FS_POSIX_ACL` would fail, so Kconfig selection is important.

## Test and Build Signals
Build signals are clean compilation for base CephFS and feature-enabled variants. Link errors involving ACL, cache, or crypto symbols indicate Makefile/Kconfig mismatch. Runtime signal for this file is successful module load or built-in filesystem registration with the selected optional features present.
