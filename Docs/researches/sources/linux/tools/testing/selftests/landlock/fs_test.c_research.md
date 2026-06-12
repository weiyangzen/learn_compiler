# Research: sources/linux/tools/testing/selftests/landlock/fs_test.c

## Purpose

This file is the filesystem-focused Landlock selftest suite. It exercises the userspace Landlock ABI around `LANDLOCK_RULE_PATH_BENEATH` rules, layered rulesets, filesystem access right handling, mount topology changes, file creation/removal/rename/link behavior, truncation, device ioctls, pathname Unix socket resolution, disconnected paths, overlayfs behavior, filesystem-specific inode tagging, and audit records for denied filesystem operations.

The tests build temporary filesystem topologies under `TMP_DIR`, usually on a private tmpfs mount, then apply Landlock domains and assert precise syscall outcomes. A large part of the suite is not only "allowed vs denied"; it also checks which errno wins in ambiguous cases, especially `EACCES` versus `EXDEV` for reparenting and `EPERM` for mount topology changes.

## Important APIs And Data Structures

- Landlock syscalls and constants:
  - `landlock_create_ruleset()`, `landlock_add_rule()`, `landlock_restrict_self()` via helpers from the included local headers.
  - `struct landlock_ruleset_attr` with `handled_access_fs` and, in topology cross-checks, `handled_access_net`.
  - `struct landlock_path_beneath_attr` with `parent_fd` and `allowed_access`.
  - Access right masks including `LANDLOCK_ACCESS_FS_EXECUTE`, `WRITE_FILE`, `READ_FILE`, `READ_DIR`, `REMOVE_DIR`, `REMOVE_FILE`, `MAKE_*`, `REFER`, `TRUNCATE`, `IOCTL_DEV`, and `RESOLVE_UNIX`.
- Local access masks:
  - `ACCESS_FILE` groups file-object rights: execute, read/write file, truncate, ioctl device, and resolve Unix.
  - `ACCESS_ALL` groups all filesystem rights known to this file.
  - `ACCESS_RO` and `ACCESS_RW` are convenience read-only/read-write masks used in many policy checks.
- Temporary path constants:
  - `dir_s1d1`, `dir_s1d2`, `dir_s1d3`, `dir_s2d1`, `dir_s2d2`, `dir_s2d3`, `dir_s3d1`, `dir_s3d2`, and related file constants define the base `layout1` tree.
  - `dir_s3d2` is explicitly a nested mount point, which lets the tests distinguish ordinary path ancestry from mount-root behavior.
  - Later sections add bind-mount and overlayfs paths such as `bind_dir_s1d3`, `LOWER_*`, `UPPER_*`, and `MERGE_*`.
- Mount option data:
  - `struct mnt_opt` describes a mount source, type, flags, and data string.
  - `mnt_tmp` is the default tmpfs test mount with `size=4m,mode=700`.
- Policy rule data:
  - `struct rule { const char *path; __u64 access; }` is the main compact representation for path-beneath rules.
  - `create_ruleset()`, `add_path_beneath()`, and `enforce_fs()` convert these arrays into Landlock rulesets and enforce them.
- Fixture variants:
  - `ftruncate` variants cover combinations of handled/allowed write and truncate rights.
  - `ioctl` variants cover handled, allowed, and unhandled `LANDLOCK_ACCESS_FS_IOCTL_DEV` behavior.
  - `scoped_domains` variants are supplied by `scoped_base_variants.h` and drive parent/child Unix socket resolution tests.
  - `layout4_disconnected_leafs` and `layout5_disconnected_branch` variants encode expected read/rename/exchange outcomes for disconnected bind-mount paths.
  - `layout3_fs` variants cover tmpfs, ramfs, cgroup2, proc, sysfs, and hostfs/bind behavior when supported.
- Small syscall wrappers:
  - Fallback wrappers are provided for `renameat2()` and `open_tree()`.
  - `sys_execveat()` directly invokes `__NR_execveat` for `AT_EXECVE_CHECK`.
  - Helpers such as `test_open()`, `test_rename()`, `test_exchange()`, `test_truncate()`, `test_creat()`, and `test_ftruncate()` normalize syscalls into `0` or `errno` values for assertions.

## Control Flow

The file starts by defining path constants and helper routines for filesystem setup. `prepare_layout_opt()` disables capabilities, creates `TMP_DIR`, unshares mount and cgroup namespaces, mounts a private filesystem at `TMP_DIR`, makes it private, and clears `CAP_SYS_ADMIN`. `cleanup_layout()` unmounts and removes the temporary tree. `create_layout1()` builds the primary directory/file tree and mounts a nested tmpfs at `dir_s3d2`; `remove_layout1()` tears it down.

The first tests validate baseline behavior: unrestricted opens succeed, invalid Landlock API usage returns the expected `EBADF`, `EBADFD`, `EINVAL`, or `ENOMSG`, unknown access bits are rejected, and file-only versus directory-capable rights are checked. The helper path through `create_ruleset()` and `enforce_fs()` then becomes the normal control flow for the rest of the file.

The core access-right tests progressively apply Landlock layers and verify the effective policy. Same-layer overlapping rules are ORed, while separately enforced rulesets restrict by layering. Tests such as `effective_access`, `unhandled_access`, `ruleset_overlap`, `layer_rule_unions`, `interleaved_masked_accesses`, `inherit_subset`, `inherit_superset`, and `max_layers` check policy composition, unhandled rights, O_PATH behavior, inheritance from ancestors, and the maximum supported layer count.

Mount and namespace tests verify that path rules interact correctly with mount roots and topology operations. Rules may be placed directly on mount points or ancestors over mount points; root-directory rules are also tested. `rule_inside_mount_ns`, `mount_and_pivot`, `move_mount`, `topology_changes_with_net_only`, and `topology_changes_with_net_and_fs` check `pivot_root`, mount, remount, move_mount, unmount, and the distinction between network-only and filesystem-handling Landlock domains.

Relative path tests enforce a base policy, optionally change directory or chroot, then verify `.`/`..` and absolute path resolution. Execute tests copy `./true` into the temp tree and compare `execve()` with `execveat(..., AT_EXECVE_CHECK)`.

Creation, deletion, link, rename, and reparenting tests dominate the middle of the file. They check the individual `MAKE_*`, `REMOVE_*`, and `REFER` rights for files, directories, symlinks, special files, hard links, plain renames, and `RENAME_EXCHANGE`. Cross-parent operations are carefully asserted against `EXDEV` when refer-like movement is denied and against `EACCES` when make/remove rights are missing. The reparenting tests also verify domain-superset rules: moving an object must not grant it more applicable rights through a new parent unless the object already has the relevant rights.

Truncation and file descriptor tests check pre- and post-`LANDLOCK_ACCESS_FS_TRUNCATE` semantics. They cover `truncate()`, `creat()`, `open(... O_TRUNC)`, `ftruncate()` on descriptors opened before and after restrictions, descriptor passing across processes, memfd descriptors, O_PATH descriptors, `/proc/self/fd` handling for unlinked files, and pipes.

Ioctl tests distinguish blanket-permitted commands from device-specific commands controlled by `LANDLOCK_ACCESS_FS_IOCTL_DEV`. They verify character/block device behavior using `/dev/null` and `/dev/zero`, and explicitly exempt named pipes, directory descriptors, regular memfd use, and named Unix socket descriptors from device ioctl restrictions.

Unix domain socket tests use pathname sockets and the `LANDLOCK_ACCESS_FS_RESOLVE_UNIX` right. Parent/child fixtures check which process domain matters when connecting or sending to a named socket, and the coredump test verifies that a kernel-initiated coredump socket connection is not blocked by a restricted crashing process.

Bind-mount and disconnected-path suites build more complex topologies. `layout1_bind` binds `dir_s1d2` onto `dir_s2d2` and tests same-content/same-inode policy behavior, cross-mount reparenting, and operations through opened file descriptors after a source subtree is renamed away. `layout4_disconnected_leafs` and `layout5_disconnected_branch` are table-driven stress tests for ancestor selection after bind mounts and renames make paths disconnected; they assert read, same-directory rename, cross-directory rename, and exchange outcomes.

Overlayfs tests create lower, upper, work, and merge directories on tmpfs-backed mounts, then compare access to lower/upper paths with access through the overlay merge tree. The test intentionally applies successive layers at base directories, data directories, subdirectories, files, and merge-only scope to ensure overlay paths are evaluated independently from their backing files.

Filesystem-variant tests mount several filesystem types when supported and verify that rules tied to parent directories, mount roots, child directories, or individual files can authorize access to a target file while denying `/dev/null`. They also unmount filesystems referenced by rulesets to validate inode lifetime handling.

The final audit suite installs an audit filter, triggers denied Landlock operations, and matches expected `AUDIT_LANDLOCK_ACCESS` records. It covers execute, read, write, read directory, make/remove, refer/link/rename/exchange, truncate, ioctl device, Unix socket resolution, and mount topology blockers, including extra audit fields such as `ioctlcmd`.

## Dependencies

This file depends on Linux-specific headers and kernel features: Landlock UAPI, mount namespace syscalls, capabilities, audit support, cgroups, overlayfs, tmpfs/ramfs/proc/sysfs, ioctl command definitions, Unix domain sockets, memfd, `renameat2`, `open_tree`, `move_mount`, `pivot_root`, and `execveat`.

It includes two local headers, `audit.h` and `common.h`, and a variant header, `scoped_base_variants.h`. From this file alone, their provided surface includes the kselftest fixture macros, Landlock syscall helpers, capability helpers such as `set_cap()`, `clear_cap()`, `disable_caps()`, `drop_caps()`, enforcement helpers such as `enforce_ruleset()` and `drop_access_rights()`, binary path constants such as `bin_sandbox_and_launch` and `bin_wait_pipe`, file-descriptor passing helpers, regex/audit helpers, and constants such as `TMP_DIR`.

Runtime dependencies are substantial. Many tests require temporary `CAP_SYS_ADMIN`, `CAP_MKNOD`, `CAP_SYS_CHROOT`, `CAP_DAC_OVERRIDE`, `CAP_SETUID`, or `CAP_AUDIT_CONTROL`, although most tests deliberately disable or drop capabilities before enforcing Landlock. Some tests skip if `/proc/filesystems` does not list the requested filesystem or if the current filesystem magic does not match the hostfs requirement.

## Integration Points

The suite integrates with the Linux kselftest harness through `FIXTURE`, `FIXTURE_SETUP`, `FIXTURE_TEARDOWN_PARENT`, `FIXTURE_VARIANT`, `TEST`, `TEST_F`, `TEST_F_FORK`, and `TEST_HARNESS_MAIN`. The forked tests isolate process-local Landlock domains, credentials, namespaces, chroot state, and fatal exec/crash behavior.

It integrates with Landlock through user-visible ABI calls and validates kernel behavior from userspace syscall results. The tests are structured as regression coverage for Landlock rule validation, path-beneath evaluation, access mask handling, layer composition, mount object lifetime, domain transition semantics, and audit logging.

It integrates with the VFS and mount subsystem by creating private mount namespaces, bind mounts, overlay mounts, nested tmpfs mounts, and disconnected dentries through rename operations. This is important because Landlock policy decisions depend on path walks, mount ancestry, and inode/domain access collection.

It integrates with process and IPC behavior through fork/exec, descriptor passing on socketpairs, pathname Unix sockets, pipes, coredump socket delivery, `/proc/self/fd`, and namespace files under `/proc/self/ns`.

## Risks

The tests are sensitive to kernel configuration, available filesystems, capabilities, namespace support, and audit configuration. Environments without overlayfs, cgroup2, proc/sysfs mounts, audit control, or specific capabilities will skip or fail sections that depend on them.

Errno precedence is a major maintenance risk. Many assertions intentionally distinguish `EACCES`, `EXDEV`, `EPERM`, `EBADF`, `EBADFD`, `ENOMSG`, `ENOENT`, `EISDIR`, `ENOTDIR`, and `EBUSY`. A kernel change that is functionally close but returns a different errno can break the test and may indicate either a regression or a changed userspace ABI expectation.

The disconnected-path and bind-mount tests are high risk because they rely on subtle VFS ancestry and mount visibility rules. Small changes to path-walk internals, mount propagation, or dentry lifetime can alter which ancestor rules should be considered.

The audit tests rely on generated audit log text, path canonicalization via `realpath()`, regex escaping, and audit record ordering/counting. They may be brittle if audit formatting changes even when enforcement remains correct.

The coredump test modifies `/proc/sys/kernel/core_pattern` and restores it in teardown. A failure between setup and teardown could leave global kernel state altered in a poorly isolated environment.

## Test And Build Signals

The primary build signal is whether this C file compiles as part of the Landlock selftests with the local kselftest support headers and Linux UAPI headers. Because it uses newer syscalls and constants, compilation also signals that the source tree provides matching definitions or the file's fallback wrappers are sufficient.

The strongest runtime signal is the full selftest result from this binary. Passing all tests indicates that Landlock filesystem rights, path-beneath rules, layering, topology restrictions, refer/reparent semantics, truncate/ioctl handling, Unix socket resolution, disconnected mount behavior, overlayfs handling, filesystem tagging, and audit logging match the expected ABI.

Skip messages are expected for unsupported filesystem variants, especially overlayfs or specific `layout3_fs` variants. These skips are environment signals rather than failures.

Failure clusters are diagnostic:

- Early API failures point to Landlock syscall validation or ABI constant mismatches.
- Broad open/read/write failures point to access mask composition or layer enforcement.
- Rename/link failures usually point to `REFER`, make/remove rights, reparent domain-superset logic, or errno precedence.
- Mount/topology failures point to filesystem-domain handling of mount, remount, move_mount, pivot_root, or unmount.
- Truncate and ioctl failures point to newer access rights being enforced at open time or descriptor-operation time incorrectly.
- Unix socket failures point to `LANDLOCK_ACCESS_FS_RESOLVE_UNIX` scoping between client/server processes.
- Overlay/disconnected failures point to VFS path walk, mount stacking, or inode access collection behavior.
- Audit failures point to blocker calculation, path reporting, domain/access record accounting, or extra fields such as ioctl command logging.
