# Research: sources/linux/security/apparmor/include/path.h

## Purpose
This header declares path-name generation and shared pathname buffer APIs used by file, mount, and socket-path mediation.

## Important APIs/data structures
`enum path_flags` controls path treatment: directory suffixing, socket conditions, disconnected path connection, chroot-relative lookup, namespace-root connection, deleted-file delegation, and deleted-path mediation. `aa_path_name()` resolves a `struct path` into a policy name using caller-supplied flags and buffer. `aa_get_buffer()` and `aa_put_buffer()` manage reusable path buffers.

## Control flow
Callers obtain a buffer, call `aa_path_name()` to produce a pathname plus optional info string, perform policy matching, and return the buffer. Atomic callers pass `IN_ATOMIC` or `true` to request allocation behavior suitable for atomic contexts.

## Dependencies
The header uses Linux `struct path` and AppArmor path flag conventions. Buffer allocation is implemented in `lsm.c`, and path resolution is implemented outside this header.

## Integration points
File mediation in `file.h`/LSM hooks depends on canonical names generated through this API. `lib.h` provides `path_mediated_fs()` to skip non-user filesystems before path generation. The buffer pool in `lsm.c` is sized by `aa_g_path_max`.

## Risks
Path flags have security semantics: disconnected, chroot-relative, and deleted paths must be represented consistently with policy expectations. Buffer exhaustion or undersized `aa_g_path_max` can turn into mediation failures. Atomic-context callers must not trigger sleeping allocation paths.

## Test/build signals
Runtime signals include correct policy names for normal, deleted, disconnected, chrooted, and socket paths. Build signals include successful linkage of path users to `aa_get_buffer()`, `aa_put_buffer()`, and `aa_path_name()`.
