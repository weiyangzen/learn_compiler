# Research: sources/linux/drivers/message/fusion/lsi/mpi_type.h

## Purpose

`mpi_type.h` is the base type-definition header for the LSI Fusion MPT MPI interface headers. It defines fixed-width integer aliases, 64-bit split-word structures, and pointer aliases used by the message, event, RAID, SAS, LAN, target-mode, and toolbox protocol headers in the same directory.

## Important APIs/Data Structures

- `MPI_POINTER` defaults to `*` unless a consumer has already defined it, preserving an old portability hook for alternate pointer models.
- Scalar aliases map MPI protocol names to C integer types: `S8`, `U8`, `S16`, `U16`, `S32`, and `U32`.
- `S64` and `U64` are structures with `Low` and `High` 32-bit fields rather than native 64-bit integer typedefs. This makes the wire layout explicit for firmware message fields.
- Pointer aliases such as `PU8`, `PU32`, `PS64`, and `PU64` provide legacy MPI-style pointer names.

## Control Flow

There is no executable control flow. The only conditional path is the preprocessor guard that preserves any external `MPI_POINTER` definition before assigning the default near-pointer form.

## Dependencies

This header depends on the includer having definitions for `int32_t` and `u_int32_t` available. It does not include the standard or kernel headers that define them, so it is meant to be included after the broader MPI/kernel type environment has been established.

## Integration Points

All listed MPI protocol headers use the aliases from this file for wire-accurate field widths. The split `U64`/`S64` layout is especially important for SAS addresses, firmware headers, counters, and DMA addresses in adjacent headers.

## Risks

- The `u_int32_t` spelling is not ISO C standard; portability depends on the kernel or platform type headers already defining it.
- `S64`/`U64` are not native arithmetic types, so code must not assume normal 64-bit integer operators work on these fields.
- Structure layout is part of the firmware ABI. Changing typedef widths or pointer macro behavior would silently break all dependent message layouts.

## Test/Build Signals

Successful compilation of any Fusion MPI consumer is the main signal. Useful checks include compiling headers that use `U64` fields, verifying no missing `int32_t`/`u_int32_t` typedef errors occur, and ensuring generated structure sizes remain compatible with documented MPI offsets.
