# Research: sources/linux/tools/include/nolibc/nolibc.h

## Purpose

`nolibc.h` is the umbrella entry point for the nolibc header set. It provides a libc-like environment for tiny static programs by composing architecture syscall glue, types, syscall wrappers, common libc helpers, and runtime support.

## Important APIs and Data Structures

The key API is the include graph itself: `std.h`, `arch.h`, `types.h`, `sys.h`, `sys/*` wrappers, `ctype.h`, `elf.h`, `sched.h`, `signal.h`, `unistd.h`, `stdio.h`, `stdlib.h`, `string.h`, `time.h`, `stackprotector.h`, `dirent.h`, `fcntl.h`, `getopt.h`, `poll.h`, `math.h`, `err.h`, `byteswap.h`, and `endian.h`. It also defines the `NOLIBC` marker macro.

## Control Flow

There is no runtime flow in this file. Compile-time inclusion first establishes low-level types and architecture syscall definitions, then layers higher-level wrappers and libc-like utilities.

## Dependencies

The dependencies are all nolibc sibling headers plus the Linux UAPI headers pulled in by those siblings. The selected architecture header depends on compiler target macros.

## Integration Points

Programs can build with `-include nolibc.h` or place the nolibc directory on the include path. The header is also included recursively by most individual nolibc headers to make global symbols available.

## Risks

Because it includes many headers, order and include guards are critical. The umbrella intentionally implements a limited libc subset, so portable code must not assume full glibc/POSIX coverage.

## Test and Build Signals

Signals include building static freestanding examples with `-nostdlib`, direct inclusion of individual headers, no duplicate-definition issues from recursive includes, and successful nolibc selftests across supported architectures.
