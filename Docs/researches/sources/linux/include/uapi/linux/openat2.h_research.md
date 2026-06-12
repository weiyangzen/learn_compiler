# Research: sources/linux/include/uapi/linux/openat2.h

## Purpose
This header defines the argument structure and path resolution flags for the `openat2(2)` syscall. It extends `openat(2)` with strict flag validation and scoped path resolution controls.

## Important APIs/Data Structures
`struct open_how` contains `flags`, `mode`, and `resolve` fields. `RESOLVE_NO_XDEV`, `RESOLVE_NO_MAGICLINKS`, `RESOLVE_NO_SYMLINKS`, `RESOLVE_BENEATH`, `RESOLVE_IN_ROOT`, and `RESOLVE_CACHED` define path-walk restrictions and cache-only behavior.

## Control Flow
Userspace fills `struct open_how`, passes its size to `openat2(2)`, and receives an fd or an error. With only `flags` and `mode`, behavior approximates `openat(2)`, but invalid or unknown bits return `-EINVAL`. `resolve` flags constrain traversal before a file is opened.

## Dependencies
The header includes `<linux/types.h>`. It references standard `O_*` flags by contract but does not include the fcntl header itself.

## Integration Points
The ABI is used by sandboxing libraries, container runtimes, package managers, and security-sensitive file access code. It integrates directly with the `openat2` syscall entry point.

## Risks
`mode` must be zero unless creation flags require it. `RESOLVE_NO_SYMLINKS` implies blocking magic links, and the comment contains a likely typo naming `OEXT_NO_MAGICLINKS`; callers should follow the `RESOLVE_*` constants. `RESOLVE_CACHED` can return `-EAGAIN` and must be retried or handled.

## Test/Build Signals
Build tests verify `struct open_how` layout and flag constants. Runtime tests should cover invalid flags, nonzero mode without create flags, symlink and mount traversal rejection, `RESOLVE_IN_ROOT` scoping, and `RESOLVE_CACHED` fallback handling.
