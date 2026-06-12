# Research: sources/llvm-project/compiler-rt/lib/xray/xray_fdr_log_writer.h

## Purpose

`xray_fdr_log_writer.h` implements low-level serialization of FDR records into a `BufferQueue::Buffer` and maintains the buffer's published extents.

## Important APIs and Data Structures

Template helpers `SerializerImpl`, `AggregateSizes`, and `createMetadataRecord()` build metadata payloads from typed values. `FDRLogWriter` tracks a current buffer and `NextRecord` pointer. It exposes `writeMetadata()`, `writeMetadataRecords()`, `writeFunction()`, `writeFunctionWithArg()`, `writeCustomEvent()`, `writeTypedEvent()`, `getNextRecord()`, `resetRecord()`, and `undoWrites()`.

## Control Flow

Callers reserve space before invoking writer methods. Each write copies bytes into `NextRecord`, advances the pointer, issues a release fence, and atomically increments `Buffer.Extents` so concurrent readers see only completed records. `resetRecord()` rewinds to the buffer start and clears extents. `undoWrites()` backs out recently written records for FDR short-function filtering.

## Dependencies

It depends on `BufferQueue`, FDR record layouts, sanitizer `internal_memcpy`, sanitizer atomics, and standard tuple/type-trait utilities.

## Integration Points

`FDRController` owns the sequencing and calls this writer for all FDR function and event records. FDR flushing and buffer iteration read the extents updated here.

## Risks

Boundary checks are TODOs in writer methods, so correctness depends on controller-side `hasSpace()` checks. Extents updates must include exactly the bytes written; a mismatch makes readers truncate or overread records. `writeTypedEvent()` increments extents by `EventSize` after writing metadata plus payload, which is a notable area for tests.

## Test and Build Signals

Signals include FDR log writer unit tests, record-size assertions, tests for argument/custom/typed events, and concurrent buffer-processing tests that rely on release/acquire ordering around extents.
