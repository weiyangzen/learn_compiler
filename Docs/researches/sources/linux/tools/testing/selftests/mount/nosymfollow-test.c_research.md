# Research: sources/linux/tools/testing/selftests/mount/nosymfollow-test.c

## Purpose
`nosymfollow-test.c` validates `MS_NOSYMFOLLOW` mount behavior. It confirms symlink traversal works before remount, fails with `ELOOP` after remounting with `MS_NOSYMFOLLOW`, and that `readlink()`, `realpath()`, and `statfs()` behavior match expectations.

## Important APIs/Data Structures
- Defines fallback constants `MS_NOSYMFOLLOW` and `ST_NOSYMFOLLOW`.
- Uses fixed paths `/tmp/data`, `/tmp/symlink`, and `/tmp`.
- Provides helpers for user/mount namespace setup, proc uid/gid map writes, symlink setup, and test assertions.

## Control Flow
- `main()` creates a new user namespace, maps current uid/gid to root inside it, creates a new mount namespace, and mounts ramfs on `/tmp`.
- It creates a data file and symlink, runs tests without `nosymfollow`, remounts `/tmp` with `MS_REMOUNT | MS_NOSYMFOLLOW`, then runs tests expecting symlink traversal denial.
- Any unexpected result calls `die()` and exits failure.

## Dependencies
- Requires user namespaces, mount namespaces, ramfs, and permission to mount inside the new namespace.
- Uses `/proc/self/setgroups`, `/proc/self/uid_map`, and `/proc/self/gid_map`.

## Integration Points
- Built by the mount Makefile and invoked by `run_nosymfollow.sh`.
- Tests the kernel mount flag and the `statfs().f_flags` reporting path together.

## Risks
- Uses fixed `/tmp` paths inside a private mount namespace; setup must succeed to avoid impacting assumptions.
- `realpath()` still resolving the symlink is expected here, so the distinction between path traversal open and metadata operations is important.
- Environments with disabled unprivileged user namespaces will fail rather than skip in this C file.

## Test/Build Signals
- No kselftest TAP output is emitted; success is exit zero, failure prints an error and exits nonzero.
