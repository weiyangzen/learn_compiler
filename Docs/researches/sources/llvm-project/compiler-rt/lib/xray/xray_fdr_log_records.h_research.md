# Research: sources/llvm-project/compiler-rt/lib/xray/xray_fdr_log_records.h

## Purpose

`xray_fdr_log_records.h` defines the compact binary record formats used by XRay FDR logs.

## Important APIs and Data Structures

`RecordType` distinguishes function and metadata records. `MetadataRecord` is a packed 16-byte record with a one-bit type, seven-bit kind, and 15-byte payload. Metadata kinds include new buffer, CPU id, TSC wrap, walltime, custom/typed event markers, call argument, buffer extents, and PID. `FunctionRecord` is a packed 8-byte record with kind, 28-bit function id, and 32-bit TSC delta.

## Control Flow

This header has no runtime flow. Writers construct these records and readers interpret the byte stream according to their fixed sizes and kind fields.

## Dependencies

It depends only on `<cstdint>`, compiler packing/alignment attributes, and consumers agreeing on the same layout.

## Integration Points

`FDRLogWriter` creates and writes these records. `FDRController` decides when metadata is needed. `xray_fdr_logging.cpp` emits `BufferExtents` records before serialized buffers.

## Risks

The binary log ABI depends on exact sizes, bitfield layout assumptions, and packed alignment. Function ids are limited to 28 bits in FDR records. Large TSC deltas require metadata preambles; otherwise deltas can overflow.

## Test and Build Signals

Signals include the static assertions for 16-byte metadata and 8-byte function records, FDR log writer tests, cross-platform reader compatibility, and trace decoding tests for every metadata kind.
