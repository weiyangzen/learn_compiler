# Research: sources/linux/scripts/cc-can-link.sh

## Purpose

`cc-can-link.sh` checks whether a compiler command can compile and link a minimal C program.

## Important APIs and Data Structures

- The script accepts the compiler command as `$@`, preserving multi-word compiler wrappers.
- It feeds a tiny C program on stdin using `-x c -`.
- It enforces `-Werror` and linker fatal warnings, then discards output by linking to `/dev/null`.

## Control Flow

The script pipes a simple `main()` that calls `printf()` into the provided compiler command. The compiler must preprocess, compile, and link successfully. All normal output and diagnostics are redirected to `/dev/null`; the script's exit status is the compiler command's result.

## Dependencies

It depends on POSIX shell, a C compiler command, standard C headers, and linker support for `-Wl,--fatal-warnings`.

## Integration Points

kbuild can use this helper during compiler capability checks to distinguish compile-only toolchains from commands that can also link host or target probes.

## Risks

The test includes `<stdio.h>` and links a libc-using program, so freestanding cross toolchains may fail even if they can compile kernel code. Some compilers or linkers may not support `--fatal-warnings`, causing a conservative failure.

## Test and Build Signals

Signals include exit zero for a normal system compiler such as `gcc` or `clang`, nonzero for compile-only or broken linker setups, and no stdout/stderr noise during kbuild feature probing.
