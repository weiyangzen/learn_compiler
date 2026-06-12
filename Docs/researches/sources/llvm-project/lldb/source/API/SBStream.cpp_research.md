# Research: sources/llvm-project/lldb/source/API/SBStream.cpp

## Purpose
`SBStream.cpp` implements a public stream abstraction used by SB APIs for formatted descriptions and output redirection.

## Important APIs/data structures
`SBStream` owns `Stream` in `m_opaque_up`, initially a `StreamString`, and tracks `m_is_file`. APIs include validity, `GetData`, `GetSize`, `Print`, `Printf`, redirection to path/file handle/`SBFile`/`FileSP`/file descriptor, `operator->`, `get`, `ref`, and `Clear`.

## Control flow
String-backed streams expose cached data and size. Redirection copies any existing string-backed data into a local string, opens or wraps the requested file, replaces the stream with `StreamFile`, marks file-backed state, and writes preserved data. Opening failures are logged and leave the old stream intact for path redirection. `Clear` clears string-backed streams but resets file-backed streams.

## Dependencies
Dependencies include `Stream`, `StreamString`, `StreamFile`, `File`, `NativeFile`, `FileSystem`, `SBFile`, logging/status support, and instrumentation.

## Integration points
`SBStream` is used across many SB wrappers for descriptions, JSON serialization, instruction dumps, process status, and source display.

## Risks
`GetData` returns null once redirected to a file. `Print` forwards `str` to `Printf("%s", str)` without checking null, so null input risks undefined formatting behavior. File redirection ownership flags must be correct to avoid closing handles unexpectedly or leaking them. `Printf` is not instrumented and ignores null formats.

## Test/build signals
Tests should cover string accumulation, file redirection preserving prior data, append/truncate behavior, descriptor/handle ownership, clear semantics for string versus file streams, and failed file opens. Build signals include `FileSystem::Open`, `StreamFile`, and `StreamString` API changes.
