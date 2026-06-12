# Research: sources/llvm-project/lldb/source/Target/TraceDumper.cpp

## Purpose
`TraceDumper.cpp` converts trace cursor data into CLI text, JSON records, or a reconstructed function-call forest. It resolves instruction symbol context, disassembles instructions, formats events/errors/instructions, and groups trace instructions into call-tree segments.

## Important APIs and data structures
- `TraceDumper` owns a `TraceCursorSP`, `TraceDumperOptions`, and an `OutputWriter`.
- `OutputWriterCLI` and `OutputWriterJSON` implement textual and JSON output.
- `TraceItem` carries item ID, timestamp, event/error/instruction data, symbol info, CPU, hardware clock, and sync metadata.
- `SymbolInfo` stores execution context, resolved address, symbol context, disassembler, and instruction.
- `FunctionCall`, `TracedSegment`, and `UntracedPrefixSegment` model reconstructed call trees.

## Control flow
Construction creates an output writer, positions the cursor by ID, beginning, or end, sets direction, and applies skip. `DumpInstructions()` iterates until the requested instruction count or cursor exhaustion, emits selected events, errors, and instructions, and resolves symbol/disassembly data unless raw output is requested. Symbol context and disassembly are reused from the previous instruction when possible. `DumpFunctionCalls()` builds a forest by walking the cursor, appending instructions to the current call, creating nested calls at function starts or call instructions, returning to ancestors on return instructions, and starting new roots around errors or CPU-change events. Writers render either CLI grouped stop contexts and disassembly or JSON objects and nested call-tree objects.

## Dependencies
The file depends on `TraceDumper`, `TraceCursor`, `Module`, `CompileUnit`, `Function`, `ExecutionContext`, `Process`, `SectionLoadList`, symbol contexts, disassemblers, line entries, LLVM formatting, and JSON streaming.

## Integration points
Trace command implementations use this dumper to present trace data. It integrates with `TraceCursor` for traversal, target symbolication for addresses, disassembler plugins for instruction detail, and `TraceDumperOptions` for JSON, raw, events-only, timestamps, control-flow-kind, direction, count, and call-tree behavior.

## Risks
Call-tree reconstruction is heuristic: it treats first instruction of a symbol as a call target, uses instruction control-flow kind when available, assumes returns can be matched by ancestor symbol context, and resets on CPU changes. Bad or missing symbols, inlining metadata, or disassembly can produce misleading call trees. JSON output encodes many numeric values as strings for stability, which consumers must expect. `ToOptionalString()` treats only null pointers as absent, not empty strings, despite its comment.

## Test/build signals
Tests should cover CLI and JSON output, raw versus symbolicated instructions, event filtering, timestamp fields, error runs, no-more-data behavior, function-call forest creation for calls/returns/errors/CPU changes, and missing symbol/disassembly data. Build coverage requires Target, Core, Symbol, disassembler, and LLVM JSON support.
