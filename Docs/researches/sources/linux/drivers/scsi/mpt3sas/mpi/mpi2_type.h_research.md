# Research: sources/linux/drivers/scsi/mpt3sas/mpi/mpi2_type.h

## Purpose

`mpi2_type.h` supplies the basic integer and pointer aliases used by the MPI v2 message headers in the `mpt3sas` MPI subset. It is a small compatibility layer that maps specification-style names (`U8`, `U16`, `U32`, `U64`) onto Linux fixed-width types and little-endian integer annotations. The file has no executable behavior; its value is ABI consistency for the packed controller message structures defined by sibling headers.

## Important APIs/Data Structures

- `U8` aliases `u8`.
- `U16`, `U32`, and `U64` alias `__le16`, `__le32`, and `__le64`, preserving the on-wire little-endian nature of MPI fields.
- `U64` is additionally marked `__attribute__ ((aligned(4)))`, which matters because many MPI layouts place 64-bit fields at 4-byte boundaries instead of natural 8-byte boundaries.
- Pointer aliases `PU8`, `PU16`, `PU32`, and `PU64` mirror the scalar aliases for code that follows the original MPI naming convention.

## Control Flow

There is no runtime control flow. The only compile-time branch is `#ifndef MPI_TYPE_H`, which avoids redefining the same base aliases if an older or common MPI type header already provided them. The header guard `MPI2_TYPE_H` prevents repeated inclusion.

## Dependencies

The file assumes Linux integer and endian typedefs are already visible: `u8`, `__le16`, `__le32`, and `__le64`. It does not include those definitions directly. Consumers must include it from a context where kernel type headers or a higher-level MPI header have already established these names.

## Integration Points

All assigned MPI headers depend conceptually on these typedefs because their request, reply, event, and diagnostic structures are written in terms of `U8`, `U16`, `U32`, and `U64`. The alignment choice for `U64` integrates with firmware-defined offsets in comments throughout the sibling headers, especially structures carrying DMA addresses, SAS addresses, WWIDs, timestamps, and buffer addresses.

## Risks

- Replacing these aliases with host-endian integers would hide required endian conversion and could corrupt controller messages on big-endian systems.
- Removing the 4-byte alignment attribute from `U64` could change structure layout and break the firmware ABI.
- Including this header without the kernel base types in scope will fail at compile time, but that is preferable to silently defining incompatible types.
- The `MPI_TYPE_H` compatibility condition means builds that define the older guard must ensure equivalent type definitions are already present.

## Test/Build Signals

Useful build signals are compile-time success of MPI consumers and structure size/offset checks in any driver-side tests or static assertions. Since the file defines only typedefs, there are no direct unit tests. Practical validation comes from compiling `mpt3sas` and ensuring no endian annotation warnings or ABI layout regressions appear in code that instantiates the MPI message structures.
