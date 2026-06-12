# Research: sources/gcc/libgo/runtime/go-nosys.c

## Purpose
This file supplies fallback stubs for libc or kernel-entry functions that may be missing on a target platform, letting libgo and `syscall` compile against a uniform surface.

## Important APIs/Data Structures
It defines many conditional wrappers such as accept4, dup3, epoll_create1, faccessat, fallocate, fchmodat, fchownat, futimesat, getxattr, inotify_add_watch, and 34 more. Most stubs simply set `errno = ENOSYS` and return a conventional failure value, while a few typedef fallbacks like `off64_t` and `loff_t` normalize missing C types.

## Control Flow
The file is a long series of `#ifndef HAVE_*` blocks. When configure reports a missing function or type, the matching replacement is compiled; otherwise the system-provided symbol wins. Nearly all replacements are straight-line stubs that immediately report `ENOSYS`.

## Dependencies
It depends on configure feature macros from `config.h` plus a broad set of system headers: "config.h", <errno.h>, <fcntl.h>, <math.h>, <pthread.h>, <stdint.h>, <stdlib.h>, <string.h>, <sys/types.h>, <sys/resource.h>, and 6 more.

## Integration Points
This file is the compatibility backstop under the `syscall` package and other low-level standard-library code. It lets higher layers call one name and interpret `ENOSYS` rather than scattering `#ifdef` probes throughout Go code.

## Risks
The convenience of compiling against stubs can mask real functionality gaps until runtime. The file is also broad enough that signature drift or partially available APIs on unusual libcs could lead to subtle mismatches between the configure probe result and the compiled fallback behavior.

## Test/Build Signals
Validation is mostly indirect: successful libgo/runtime build for supported targets plus runtime tests that exercise the exported symbol or startup path.
