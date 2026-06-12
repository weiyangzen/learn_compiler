# Research: sources/linux/include/asm-generic/audit_dir_write.h

## Purpose
Lists syscall audit-class entries for directory-writing operations such as creating, removing, linking, and renaming filesystem objects.

## Important APIs/Data Structures
Conditionally emits syscall numbers including rename, mkdir, rmdir, creat, link, unlink, symlink, mknod, mkdirat, renameat, and renameat2.

## Control Flow
Only preprocessor conditionals are present. Each `__NR_*` number is included only if the architecture exposes it.

## Dependencies
Requires syscall-number macros from the architecture syscall headers and an including context that consumes a raw list of numbers.

## Integration Points
Used by Linux audit syscall classification for directory-write filters and watches. `audit_write.h` includes this file to build a broader write class.

## Risks
Architecture syscall differences make unconditional entries unsafe. Omissions can cause audit policy gaps for filesystem metadata changes.

## Test/Build Signals
Cross-architecture audit builds validate conditional coverage. Runtime signal is correct audit event generation for directory-modifying syscalls.
