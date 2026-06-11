# Research: sources/libbpf/include/uapi/linux/fcntl.h

Source group: `group-004752-8a1abef71386`
Grouped report: `Docs/researches/groups/group-004752-8a1abef71386_research.md`

## `sources/libbpf/include/uapi/linux/fcntl.h`
Purpose: Linux UAPI extensions around `fcntl`/`openat`-family interfaces, beyond arch-specific base definitions. It centralizes Linux-specific command numbers, seal flags, delegation struct, directory notification flags, special dirfd/pidfd-like negative constants, and `AT_*` flags.

Important symbols/configuration: `F_SETLEASE`..`F_SETDELEG`, seal bits `F_SEAL_*`, write lifetime hints `RWH_WRITE_LIFE_*`, `struct delegation`, directory notify bits `DN_*`, special descriptors like `AT_FDCWD`, `PIDFD_SELF_THREAD`, and generic/per-syscall `AT_*` flags including rename and execveat2 flags.

Dependencies/integration: includes `<asm/fcntl.h>`, `<linux/openat2.h>`, and `<linux/types.h>`, so it layers generic Linux additions on top of arch ABI and openat2 definitions.

Risks/study notes: multiple `AT_*` values intentionally overlap across syscalls, with comments declaring misuse as undefined behavior; consumers must scope them to the right syscall. Negative FD constants are reserved ABI values and must not be treated as ordinary errors.
