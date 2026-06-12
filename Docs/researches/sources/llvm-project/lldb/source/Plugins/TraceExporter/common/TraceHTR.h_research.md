# Research: sources/llvm-project/lldb/source/Plugins/TraceExporter/common/TraceHTR.h

## Purpose
This header declares the hierarchical trace representation classes used to compress or summarize dynamic instruction traces for export.

## Important APIs/data structures
Core types are `HTRBlockMetadata`, `HTRBlock`, `IHTRLayer`, `HTRInstructionLayer`, `HTRBlockLayer`, `TraceHTR`, `HTRBlockLayerUP`, and `HTRInstructionLayerUP`. Public APIs expose metadata merging, layer unit counts, block lookup, instruction appending, call metadata recording, pass execution, export, and JSON serialization declarations.

## Control flow
The declared model starts with one instruction layer, then creates one or more block layers by repeatedly merging basic super blocks. `IHTRLayer::MergeUnits` lets each layer provide metadata for a contiguous range while the merge pass constructs higher-level blocks.

## Dependencies
The header depends on LLDB `Thread`, `Trace`, address and `ConstString` types, LLVM `DenseMap`/JSON declarations, and C++ optional, unordered maps, unordered sets, vectors, and memory ownership types.

## Integration points
`CommandObjectThreadTraceExportCTF` constructs `TraceHTR` from a trace cursor and uses `Export`. The common library lets future trace exporters reuse the HTR data model independently of CTF command plumbing.

## Risks
Block IDs are based on first-instruction load addresses, which may collide for recursive or repeated dynamic occurrences by design. The API currently exposes approximate export behavior and does not encode real timestamps. Cursor ingestion details are not visible from the header and must stay consistent with metadata assumptions.

## Test/build signals
Build tests should include the header from exporter implementations. Behavioral tests should exercise instruction layers, block layers, metadata accessors, and repeated merge passes.
