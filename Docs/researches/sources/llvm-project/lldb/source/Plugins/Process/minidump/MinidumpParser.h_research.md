# Research: sources/llvm-project/lldb/source/Plugins/Process/minidump/MinidumpParser.h

## Purpose
Declares the LLDB minidump parser wrapper around LLVM's minidump object reader.

## Important APIs/data structures
- `Range` stores a captured memory range start and an `ArrayRef` into dump data.
- `MemoryRangeVector` indexes captured memory ranges by address.
- `MinidumpParser` owns the dump `DataBufferSP`, an `llvm::object::MinidumpFile`, cached `ArchSpec`, and memory range map.
- Public APIs expose streams, module UUIDs/lists, thread lists/contexts, architecture, misc info, Linux proc status, PID, exception streams, memory lookup, memory-region building, and raw Memory64 iteration.

## Control flow
Consumers create a parser from a full minidump buffer, then call lazy accessors. Architecture and memory ranges are cached after first calculation. Region queries use sorted `MemoryRegionInfos` and can synthesize unmapped gaps.

## Dependencies
Depends on `MinidumpTypes.h`, LLDB memory/architecture/status/UUID utilities, `RangeMap`, LLVM ADT containers, and `llvm/Object/Minidump.h`.

## Integration points
Used directly by `ProcessMinidump` for core loading and by register/thread creation for context extraction. Static helpers are used to present LLDB-style memory-region information from minidump stream data.

## Risks
Many return values are empty arrays or optionals on parse failure, so callers must distinguish missing data from valid empty streams. `ArrayRef` results point into the owned data buffer, making parser lifetime important.

## Test/build signals
Header compatibility is checked by the minidump plugin build. Behavioral coverage should exercise every accessor with representative Windows, Linux, Breakpad/Crashpad, LLDB-generated, and malformed dumps.
