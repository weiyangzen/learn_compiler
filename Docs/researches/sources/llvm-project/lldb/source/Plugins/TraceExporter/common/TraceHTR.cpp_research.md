# Research: sources/llvm-project/lldb/source/Plugins/TraceExporter/common/TraceHTR.cpp

## Purpose
This file implements the hierarchical trace representation (HTR) model and export serialization used by trace exporter plugins, currently targeting Chrome Trace Format-style JSON.

## Important APIs/data structures
Implemented classes and functions include `HTRBlockMetadata`, `HTRBlock`, `IHTRLayer`, `HTRInstructionLayer`, `HTRBlockLayer`, `TraceHTR`, `BasicSuperBlockMerge`, and `toJSON` overloads. Metadata tracks first instruction load address, instruction count, and function-call frequencies; block layers store block definitions plus a trace of block IDs.

## Control flow
`TraceHTR` constructs an instruction layer from a thread cursor, but the cursor-walking implementation is currently commented out, leaving the instruction trace empty. `ExecutePasses` repeatedly applies `BasicSuperBlockMerge` until a pass no longer reduces/summarizes the layer. `BasicSuperBlockMerge` computes heads and tails by counting distinct predecessor/successor block IDs, then emits merged blocks keyed by the first instruction address. `Export` writes `toJSON(*this)` to the requested file.

## Dependencies
The file depends on `TraceHTR.h`, LLDB symbol/function/target/process headers, LLVM JSON, raw file streams, and standard containers. The commented cursor walk references `TraceCursor` instruction kinds and target symbol resolution.

## Integration points
The CTF command creates a `TraceHTR`, executes passes, and exports it. JSON output uses Trace Event Format fields (`name`, `ph`, `ts`, `dur`, `pid`, `args`) so visualization tools can render instruction and block layers.

## Risks
Because instruction-layer population is commented out, exports may be empty despite successful command execution. Block identity uses first instruction load address, so repeated blocks with identical starts are intentionally merged but address `0` is treated specially as an error. Timing is approximate and based on offsets/durations, not real trace timestamps.

## Test/build signals
Unit tests should cover metadata merging, most-frequent call selection, basic superblock merge heads/tails, JSON output shape, empty traces, and file write failures. Integration tests should detect whether the command exports nonempty events once cursor walking is restored.
