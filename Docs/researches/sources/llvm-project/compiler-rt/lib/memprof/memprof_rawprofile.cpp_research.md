# Research: sources/llvm-project/compiler-rt/lib/memprof/memprof_rawprofile.cpp

## Purpose
Serializes MemProf aggregation data into the raw binary profile format. It writes executable segment metadata, MIB records, optional encoded histograms, and stack traces into one aligned buffer.

## Important APIs/Data Structures
Important APIs and helpers include `SerializeToRawProfile`, `WriteBytes`, `RecordStackId`, `SegmentSizeBytes`, `SerializeSegmentsToBuffer`, `StackSizeBytes`, `SerializeStackToBuffer`, and `SerializeMIBInfoToBuffer`. It uses `Header`, `SegmentEntry`, `MemInfoBlock`, and `encodeHistogramCount` from `profile/MemProfData.inc`.

## Control Flow
Serialization first computes aligned section sizes, collects stack ids from `MIBMap`, counts histogram entries, allocates a buffer, writes the header with section offsets, serializes executable loaded-module ranges and build ids, removes and writes MIB entries plus histogram payloads, then writes stack ids and previous-instruction PCs.

## Dependencies
Depends on `memprof_rawprofile.h`, sanitizer internal allocator, arrays, module data, StackDepot, stack traces, vectors, and the profile data schema include.

## Integration Points
Integrates with `Allocator::FinishAndWrite`, which supplies `MIBMap` and loaded modules before writing the returned buffer to the report file. Raw profile consumers rely on the documented section order and offsets.

## Risks
Risks include endian handling bugs, offset/size miscalculation, serializing the raw histogram pointer field, freeing histogram memory after serialization, and destructive removal of MIB entries during dump. StackDepot entries must be non-empty.

## Test/Build Signals
Build signals are successful schema compatibility with `MemProfData.inc`. Tests should deserialize produced profiles, validate section offsets and alignment, include histograms and build IDs, and dump multiple profiles or reset output files.

