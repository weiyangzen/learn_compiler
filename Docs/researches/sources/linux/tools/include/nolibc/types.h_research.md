# Research: sources/linux/tools/include/nolibc/types.h

## Purpose

`types.h` defines nolibc structures, constants, and macros used by syscall wrappers and libc-like APIs.

## Important APIs and Data Structures

Important definitions include `struct timespec`, `struct timeval`, stat mode macros, directory type constants, `PATH_MAX`, `MAXPATHLEN`, `MAP_FAILED`, seek constants, reboot aliases, wait status macros, exit status macros, `struct linux_dirent64`, nolibc `struct stat`, `clockid_t`, `timer_t`, and `container_of()`.

## Control Flow

There is no runtime flow. The file conditionally defines constants if Linux headers or earlier libc headers did not provide them, and it remaps `timeval` while including `<linux/time.h>` to avoid name collision.

## Dependencies

The header includes `nolibc.h`, `std.h`, `<linux/mman.h>`, `<linux/stat.h>`, `<linux/time_types.h>`, and `<linux/wait.h>`.

## Integration Points

Most nolibc syscall wrappers consume these types. `dirent.h`, `sys/stat.h`, `sys/select.h`, `time.h`, `stdlib.h`, and `unistd.h` all depend on definitions from this file.

## Risks

Public structure layout must match caller expectations while remaining compatible with kernel data copied by wrappers. Conditional constants must not conflict with Linux UAPI definitions already present in mixed include environments.

## Test and Build Signals

Signals include structure size/layout checks, stat translation tests, wait status macro tests, directory iteration tests, and builds with different Linux header inclusion orders.
