# Research: sources/llvm-project/lldb/tools/lldb-dap/Handler/SourceRequestHandler.cpp

## Purpose
This handler implements DAP `source` for synthetic source references that represent disassembly. It resolves a source reference back to an address and returns LLDB disassembly text with a disassembly MIME type.

## Important APIs/Data Structures
- `SourceRequestHandler::Run` accepts `protocol::SourceArguments` and returns `SourceResponseBody`.
- `dap.GetSourceReferenceAddress` maps DAP source references to LLDB load addresses.
- `lldb::SBAddress`, `SBSymbol`, and `SBInstructionList` locate and format instructions.
- `SourceResponseBody.content` carries the disassembly text; `mimeType` is `text/x-lldb.disassembly`.

## Control Flow
The handler selects the source reference from `args.source.sourceReference` when present, otherwise from the legacy top-level `sourceReference`. It resolves the reference to an address, validates the `SBAddress`, and tries to get instructions for the enclosing symbol. If no symbol is available, it reads a fixed number of assembly lines from the address. Empty instruction lists become protocol errors; otherwise LLDB formats the instruction list into an `SBStream` returned as source content.

## Dependencies
The file uses `DAP.h` for source-reference lookup, `LLDBUtils.h` for shared LLDB/DAP support, protocol request/type definitions, and LLDB APIs for addresses, symbols, streams, execution contexts, targets, and instructions.

## Integration Points
The handler is paired with stack frames or disassembly flows that emit `Source` objects with `sourceReference`. Its output lets a DAP client display instruction-backed sources using the same `source` request path as real files.

## Risks
The code assumes source references are address-backed; unknown references and invalid addresses produce errors. Symbol-wide disassembly can be larger than the fallback fixed-line read. Formatting depends on LLDB's instruction description output, so changes in LLDB formatting can affect client-visible source content.

## Test/Build Signals
Tests should exercise known source references with symbols, references without symbols, unknown references, and empty instruction lists. Build coverage requires LLDB instruction and symbol APIs plus protocol source serialization.
