# Research: sources/linux/tools/testing/selftests/exec/recursion-depth.c

## Purpose
Verifies that a shebang script pointing to itself fails with `ELOOP` instead of recursing indefinitely.

## Important APIs/Data Structures
`unshare(CLONE_NEWNS)`, `mount` with `MS_PRIVATE`, ramfs mount on `/tmp`, `creat`, `write`, `execve`, and kselftest.

## Control Flow
The program enters a private mount namespace, remounts `/` private, mounts ramfs on `/tmp`, creates `/tmp/1` containing `#!/tmp/1`, then calls `execve` on it and expects `-1` with `errno == ELOOP`.

## Dependencies
Requires namespace and mount privileges or skips on `unshare` `ENOSYS`/`EPERM`; needs writable `/tmp` mount point.

## Integration Points
Targets script interpreter recursion detection in the exec path.

## Risks
Mounting over `/tmp` in a private namespace is intended but still requires privileges. A failing mount exits the test rather than skipping.

## Test/Build Signals
Single kselftest result; skip only for unsupported or unauthorized namespace creation.
