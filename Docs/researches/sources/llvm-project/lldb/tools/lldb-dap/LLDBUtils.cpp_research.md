# Research: sources/llvm-project/lldb/tools/lldb-dap/LLDBUtils.cpp

## Purpose
This file implements shared LLDB utility functions for command execution, stop-reason filtering, DAP frame-ID packing, debugger settings, error conversion, file paths, line entries, synchronous-mode scoping, and UTF-16 column conversion.

## Important APIs/Data Structures
- `RunLLDBCommands` executes configured LLDB commands with optional directive parsing and command echoing.
- `ThreadHasStopReason` filters LLDB stop reasons, excluding purely internal breakpoint stops.
- `MakeDAPFrameID`, `GetLLDBThreadIndexID`, and `GetLLDBFrameID` pack/unpack DAP frame IDs.
- `GetStopDisassemblyDisplay`, `GetStringValue`, `GetSBFileSpecPath`, and `GetLineEntryForAddress` provide small LLDB wrappers.
- `ScopeSyncMode` temporarily disables debugger async mode.
- `ToError` converts `SBError` to `DAPError`.
- `UTF16CodeunitToBytes` maps DAP UTF-16 columns into UTF-8 byte offsets.

## Control Flow
Command execution locks the supplied LLDB mutex, iterates commands, strips `?` and `!` directives when enabled, invokes the command interpreter, prints output/error conditionally, and stops early on required-command failure. Stop-reason filtering switches over LLDB reasons and inspects breakpoint stop data to ignore internal breakpoints. Frame IDs use a fixed 19-bit lower frame-id field and upper thread-index bits. UTF-16 conversion walks UTF-8 codepoints and rejects invalid bytes or positions inside surrogate-pair-equivalent codepoints.

## Dependencies
The file depends on `LLDBUtils.h`, `DAPError.h`, `JSONUtils.h`, LLDB debugger/command/thread/frame/file APIs, and LLVM JSON/string/UTF conversion utilities.

## Integration Points
Launch/attach configuration command execution, stack-frame ID routing, disassembly display preferences, source lookup, completion/evaluate column handling, and error reporting all use these helpers.

## Risks
The frame-ID packing reserves 19 bits for frame IDs; very deep stacks or unexpected frame IDs could collide/truncate. Command directive parsing changes command text before execution, so literal commands beginning with `?` or `!` require directive parsing to be disabled. UTF-16 conversion must stay aligned with client column-base settings handled elsewhere.

## Test/Build Signals
Tests should cover command directives, prompt echoing, required-command failure, internal-breakpoint stop filtering, frame-ID round trips, debugger setting parsing, UTF-16 conversion with multi-byte and four-byte UTF-8, and `SBError` conversion. Build coverage requires many LLDB SB APIs.
