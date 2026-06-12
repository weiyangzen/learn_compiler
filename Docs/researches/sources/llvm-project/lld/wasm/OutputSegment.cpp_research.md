# Research: sources/llvm-project/lld/wasm/OutputSegment.cpp

## Purpose
`OutputSegment.cpp` implements layout for wasm data output segments. It groups input data chunks, assigns offsets within a segment, handles alignment, and replaces mergeable chunks with synthetic merged chunks before final data-section serialization.

## Important APIs/Data Structures
The public methods are `OutputSegment::addInputSegment` and `OutputSegment::finalizeInputSegments`. Important fields from `OutputSegment` include `name`, `alignment`, `inputSegments`, `size`, and each input chunk’s `outputSeg` and `outputSegmentOffset`. It uses `MergeInputChunk` and `SyntheticMergedChunk` for deduplicated string-like data.

## Control Flow
`addInputSegment()` updates segment alignment, aligns the current size to the input chunk alignment, stores the chunk, sets the chunk’s output segment and segment offset, then increments total size. Later, `finalizeInputSegments()` scans existing inputs, groups live merge chunks by flags and alignment into synthetic merged chunks, finalizes those chunks, replaces the segment input list, and recomputes offsets and total size from the final list.

## Dependencies
The file depends on `OutputSegment.h`, `InputChunks.h`, lld arena allocation, LLVM alignment helpers, wasm constants, and debug logging.

## Integration Points
Writer-side segment construction calls `addInputSegment()` while collecting live data chunks. `OutputSections.cpp::DataSection::finalizeContents()` consumes finalized segment size and input offsets to write data segment headers and payload. `InputChunk::getVA()` and data-symbol address calculations depend on `outputSeg` and `outputSegmentOffset`.

## Risks
Alignment must be applied consistently before and after merge-chunk replacement. Merged chunks are expected to be live before reaching finalization. Replacing input segments changes offsets, so callers must not use final offsets before `finalizeInputSegments()` has run. Grouping by flags and alignment affects correctness of merged data.

## Test/Build Signals
Tests should cover data segment alignment, merged string data in output segments, TLS segment recognition through `.tdata`, BSS/regular segment size accounting, symbol VA calculations after merge finalization, and multiple merge groups with distinct flags or alignments.
