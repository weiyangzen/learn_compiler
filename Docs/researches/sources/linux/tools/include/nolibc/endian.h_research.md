# Research: sources/linux/tools/include/nolibc/endian.h

## Purpose

`endian.h` provides host-to-endian and endian-to-host conversion macros for nolibc.

## Important APIs and Data Structures

Important macros are `htobe16()`, `htole16()`, `be16toh()`, `le16toh()`, and the matching 32-bit and 64-bit variants. They map to Linux byteorder helpers such as `__cpu_to_be32()` and `__le64_to_cpu()`.

## Control Flow

All work happens through macro expansion. The selected Linux byteorder implementation folds constants when possible and emits swaps only when host order differs.

## Dependencies

The header includes `nolibc.h`, `stdint.h`, and `<asm/byteorder.h>`.

## Integration Points

It is included by the nolibc umbrella and can be used directly by programs parsing binary file formats, network data, or kernel structures.

## Risks

The names are macro aliases, so argument side effects follow the underlying kernel helper behavior. Availability and exact definitions depend on the architecture byteorder header.

## Test and Build Signals

Signals include little- and big-endian builds, constant conversion tests, runtime round-trip checks, and direct inclusion tests with only nolibc headers.
