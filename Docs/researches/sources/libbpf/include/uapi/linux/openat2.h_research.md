# Research: sources/libbpf/include/uapi/linux/openat2.h

Source group: `group-004752-8a1abef71386`
Grouped report: `Docs/researches/groups/group-004752-8a1abef71386_research.md`

## `sources/libbpf/include/uapi/linux/openat2.h`
Purpose: compact UAPI for `openat2(2)` argument struct and path-resolution restriction flags.

Important symbols/configuration: `struct open_how` with `flags`, `mode`, and `resolve`; resolution flags `RESOLVE_NO_XDEV`, `RESOLVE_NO_MAGICLINKS`, `RESOLVE_NO_SYMLINKS`, `RESOLVE_BENEATH`, `RESOLVE_IN_ROOT`, `RESOLVE_CACHED`.

Dependencies/integration: depends only on `<linux/types.h>` and is re-exported via `fcntl.h`.

Risks/study notes: comments explicitly state stricter validation than `openat(2)` for unknown flag bits and `mode` usage. This file is pure ABI surface; semantics live in the syscall implementation, not here.
