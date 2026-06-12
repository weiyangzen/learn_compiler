# Research: sources/llvm-project/compiler-rt/lib/scudo/standalone/chunk.h

## Purpose
This header defines Scudo chunk header layout, checksum computation, and load/store/validation helpers.

## Important APIs/Data Structures
It declares external `HashAlgorithm`, `computeChecksum`, and namespace `Chunk` with `Origin`, `State`, `PackedHeader`, `UnpackedHeader`, `AtomicPackedHeader`, bit masks, `getHeaderSize`, `getAtomicHeader`, `getConstAtomicHeader`, `computeHeaderChecksum`, `storeHeader`, `loadHeader`, and `isValid`.

## Control Flow
`computeChecksum` chooses inline hardware CRC when compiled with CRC instructions, otherwise uses runtime `HashAlgorithm` to select hardware CRC helper or BSD checksum. Header store computes a checksum with the checksum field zeroed, bit-casts to packed form, and atomically stores it. Load reads atomically, bit-casts to unpacked form, recomputes the checksum, and reports corruption on mismatch. `isValid` performs the same check without reporting.

## Dependencies
It depends on Scudo platform, atomic helpers, checksum helpers, common utilities, and report functions.

## Integration Points
Every Scudo allocation chunk uses this metadata for state, class id, origin, size/unused bytes, offset, and corruption detection.

## Risks
The bitfield layout and masks are ABI-critical. Header size must remain aligned to `SCUDO_MIN_ALIGNMENT_LOG`, and checksum correctness depends on cookie, pointer address, and packed header bytes.

## Test/Build Signals
Allocator and chunk tests passing indicate header packing, atomic access, checksum validation, and corruption reporting remain consistent.
