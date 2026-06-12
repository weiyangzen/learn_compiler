# Research: sources/linux/tools/include/nolibc/limits.h

## Purpose

`limits.h` is a minimal nolibc shim for code that includes the standard limits header.

## Important APIs and Data Structures

The file does not define additional limit macros itself. It includes `nolibc.h`, which brings in `stdint.h` and `types.h` where nolibc defines fixed-width limits and path-related constants.

## Control Flow

There is no runtime behavior; this is an include compatibility header.

## Dependencies

The only dependency is `nolibc.h`.

## Integration Points

It helps portable small programs compile against nolibc when they include `<limits.h>` but rely only on definitions provided by the nolibc umbrella.

## Risks

It is not a complete libc `<limits.h>` replacement. Code expecting every ISO/POSIX limit macro may need compiler-provided headers or additional definitions.

## Test and Build Signals

Signals include direct inclusion tests and compiling representative nolibc tools that include `<limits.h>` without pulling in a host libc.
