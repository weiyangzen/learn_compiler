# Research: sources/llvm-project/lldb/tools/lldb-dap/JSONUtils.cpp

## Purpose
This file implements shared JSON and DAP utility helpers for lldb-dap, including UTF-8-safe strings, memory-reference encoding, variable display metadata, event object creation, run-in-terminal argument construction, and debug statistics filtering.

## Important APIs/Data Structures
- `EmplaceSafeString`, `JSONToString`, `FillResponse`, and `CreateEventObject` build safe protocol JSON.
- `EncodeMemoryReference` and `DecodeMemoryReference` convert LLDB addresses to and from DAP memory-reference strings.
- `VariableDescription` extracts display name, type, value, summary, auto-summary, and evaluation path from `lldb::SBValue`.
- `ValuePointsToCode`, `PackLocation`, and `UnpackLocation` support location-reference features for variables.
- `CreateRunInTerminalReverseRequest` builds the DAP reverse request payload used to launch a target in a terminal.
- `CreateTerminatedEventObject` and `CreateInitializedEventObject` attach filtered LLDB statistics.

## Control Flow
The file is a collection of helpers rather than one linear flow. Variable description first normalizes names and formats, checks value errors, selects value/summary/type fallback display text, and builds an evaluate name when possible. Memory decoding validates object shape, string type, optional empty-string compatibility, and address syntax. Run-in-terminal construction builds adapter-launcher arguments first, appends target arguments after `--launch-target`, and conditionally adds cwd/env/stdio fields. Statistics helpers skip the large `modules` field and stringify structured containers.

## Dependencies
The file depends on `DAP.h`, protocol base/request types, LLDB structured data, target, type, value, declaration, line-entry, stream, and string-list APIs, plus LLVM JSON, UTF-8, formatting, and string utilities.

## Integration Points
Most request handlers use these helpers indirectly through protocol serialization, variable/evaluate responses, memory requests, and event emission. `SetVariableRequestHandler` uses `VariableDescription`, `ValuePointsToCode`, and `PackLocation`. Protocol request serialization uses memory-reference helpers for read/write/disassemble paths.

## Risks
Auto-summary generation dereferences pointers/references and iterates children with a time and length cap, so it can still trigger formatter or target-side work. `ValuePointsToCode` reads value data as an address and depends on line-entry resolution. Run-in-terminal argument ordering is security-sensitive because arguments after `--launch-target` are passed to the target.

## Test/Build Signals
Tests should cover invalid UTF-8 strings, memory-reference parse failures and empty compatibility, variable display fallbacks, duplicated variable names, auto summaries, location packing, run-in-terminal payloads, and statistics filtering. Build signals include broad linkage with protocol types and LLDB SB APIs.
