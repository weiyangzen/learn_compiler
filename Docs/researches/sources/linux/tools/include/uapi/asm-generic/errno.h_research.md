# Research: sources/linux/tools/include/uapi/asm-generic/errno.h

## Purpose

`asm-generic/errno.h` extends the generic Linux errno namespace beyond the base values.

## Important APIs and Data Structures

The file includes `errno-base.h` and defines additional `E*` constants through values such as `ERFKILL` and `EHWPOISON`.

## Control Flow

There is no runtime behavior. The header contributes compile-time errno constants.

## Dependencies

It depends on `<asm-generic/errno-base.h>`.

## Integration Points

Architecture errno forwarding headers include this generic version when they do not need arch-specific values. nolibc exposes these constants through its `errno.h`.

## Risks

Errno numbering is ABI-sensitive. Architecture-specific errno headers may differ for historical reasons, so forwarding decisions matter.

## Test and Build Signals

Signals include compiling code that references extended errno constants and syscall failure tests that report expected values.
