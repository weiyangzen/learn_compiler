# Research: sources/llvm-project/lldb/include/lldb/Host/LZMA.h

## Purpose
Declares optional LZMA support helpers for detecting availability and reading compressed buffer metadata.

## Important APIs/Data Structures
`lldb_private::lzma::isAvailable` and `getUncompressedSize(ArrayRef<uint8_t>)` returning an LLVM expected size.

## Control Flow
Callers check availability, then pass an input byte buffer to inspect or derive the uncompressed size before decompression workflows.

## Dependencies
Uses LLVM `ArrayRef` and `Error` support.

## Integration Points
Used by host or object/module loading code paths that can consume LZMA-compressed data when configured.

## Risks
Availability is build/configuration dependent. Malformed input must return errors rather than trusting embedded sizes.

## Test/Build Signals
Tests should run both available/unavailable configurations and malformed/valid buffer size queries.
