# Research: sources/linux/tools/testing/selftests/mount/unprivileged-remount-test.c

## Purpose
`unprivileged-remount-test.c` validates which mount flags an unprivileged user namespace may preserve or change during bind remounts, and verifies a privileged mount's flags remain stable when remounted from an unprivileged namespace.

## Important APIs/Data Structures
- Provides fallback namespace and mount flag constants.
- `read_mnt_flags()` maps `statvfs()` flags back to mount flag bits.
- `test_unpriv_remount()` forks an isolated child and tests valid and invalid remount flags.
- Specialized wrappers cover simple flags and atime mode combinations.

## Control Flow
- Each test forks so namespace and mount changes stay isolated.
- Child enters a user namespace, creates a mount namespace, mounts a filesystem on `/tmp`, enters another user namespace and mount namespace, then attempts a bind remount with allowed flags and another with invalid flags.
- `main()` checks read-only, nodev, nosuid, noexec, relatime, strictatime, noatime, nodiratime combinations, default atime, and a privileged `/dev` recursive bind remount case.

## Dependencies
- Requires user namespaces, mount namespaces, ramfs, devpts for one test, and `/proc/self/{uid,gid}_map` writes.
- Uses `fork()`, `waitpid()`, `mount()`, `statvfs()`, and setuid/setgid transitions inside namespaces.

## Integration Points
- Built by the mount Makefile and invoked through `run_unprivileged_remount.sh`.
- Tests kernel policy around unprivileged remounts across namespace boundaries.

## Risks
- Fixed use of `/tmp` and `/dev` assumes namespace isolation is correctly established.
- Environments with disabled user namespaces, missing devpts support, or restrictive mount policy can fail.
- The test exits on first failure, so later cases are not reported independently.

## Test/Build Signals
- Success is exit zero after all cases pass.
- Failure prints a specific malfunction message through `die()` and exits nonzero.
