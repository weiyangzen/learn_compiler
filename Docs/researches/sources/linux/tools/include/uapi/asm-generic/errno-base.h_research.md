# Research: sources/linux/tools/include/uapi/asm-generic/errno-base.h

## Purpose

`asm-generic/errno-base.h` defines the base Linux errno number assignments shared by generic UAPI consumers.

## Important APIs and Data Structures

The API surface is the core `E*` macro set for low errno values, such as permission, missing file, interrupted syscall, I/O error, bad file descriptor, and invalid argument constants.

## Control Flow

There is no runtime flow. The header is a constant table.

## Dependencies

The file is self-contained.

## Integration Points

`asm-generic/errno.h` includes this base table and extends it with higher errno values. nolibc `errno.h` reaches these constants through Linux errno headers.

## Risks

Errno values are ABI, so changing numbers would break user/kernel and tool compatibility. Comments and names must remain aligned with Linux UAPI.

## Test and Build Signals

Signals include compile tests for errno constants and runtime syscall failure tests that compare returned errno values with these definitions.
