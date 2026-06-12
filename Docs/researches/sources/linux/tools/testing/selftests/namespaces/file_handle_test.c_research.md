# Research: sources/linux/tools/testing/selftests/namespaces/file_handle_test.c

## Purpose
This file validates nsfs file-handle behavior. It checks that namespace file handles can be produced with `name_to_handle_at()` and reopened with `open_by_handle_at(FD_NSFS_ROOT, ...)`, and that handles are isolated across user namespace ownership boundaries.

## Important APIs/Data Structures
The main data object is dynamically allocated `struct file_handle`, usually sized as `sizeof(*handle) + MAX_HANDLE_SZ`. The tests use `FD_NSFS_ROOT` as the nsfs root file descriptor sentinel, namespace proc entries such as `/proc/self/ns/net`, and namespace creation APIs including `unshare(CLONE_NEWUSER)`, `unshare(CLONE_NEWNET)`, and related namespace flags. Verification compares `struct stat` device and inode pairs.

## Control Flow
The first group of tests drops to uid/gid 65534, opens each current namespace type, obtains a handle with `AT_EMPTY_PATH`, reopens it through `open_by_handle_at()`, and compares the reopened descriptor against the original namespace descriptor. Optional cgroup and time namespace tests skip when the proc entry is unavailable. The second group creates a child in a new user namespace, maps uid/gid, creates another namespace type, then attempts to open a handle to the parent's namespace; the expected result is `ESTALE`, proving cross-user-namespace isolation. PID namespace isolation includes an extra fork because PID namespace membership takes effect in the next child.

## Dependencies
The file depends on nsfs file-handle support, procfs namespace entries, `name_to_handle_at()`, `open_by_handle_at()`, `setresuid()/setresgid()`, and the kselftest harness. It uses Linux namespace constants from `<sched.h>` and `<linux/unistd.h>`.

## Integration Points
This suite exercises the kernel's nsfs export operations and permission checks that are also used by active-reference and `SIOCGSKNS` tests. Its expected `FD_NSFS_ROOT` behavior is shared conceptually with tests that manually construct `struct nsfs_file_handle` values.

## Risks
Several tests permanently drop process credentials inside each test process, so each `TEST()` must remain independent. Runtime behavior depends on whether nsfs supports file handles and whether `open_by_handle_at()` with `FD_NSFS_ROOT` is enabled. User namespace creation, uid/gid map writes, and namespace-specific privileges can cause skips or failures on restricted systems.

## Test/Build Signals
Supported kernels should return handles with positive `handle_bytes` and reopen matching namespace descriptors. Expected skips include unsupported nsfs file handles, unsupported `FD_NSFS_ROOT`, unavailable time/cgroup namespaces, or denied unprivileged operations. Isolation tests fail if a child in a different user namespace can reopen the parent's namespace handle.
