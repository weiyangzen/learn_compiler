# Research: sources/llvm-project/lldb/source/Utility/StreamString.cpp

## Purpose
Provides an in-memory `Stream` implementation backed by a `std::string`. It is used where LLDB needs stream formatting APIs but wants to retain output as a string buffer.

## Important APIs/Data Structures
`StreamString` derives from `Stream` and stores data in `m_packet`. Important methods include constructors, `Flush`, `WriteImpl`, `Clear`, `Empty`, `GetSize`, `GetSizeOfLastLine`, `GetString`, and `FillLastLineToColumn`.

## Control Flow
Writes append directly to `m_packet` and report all bytes written. `Clear` resets both packet contents and byte-count accounting. Last-line helpers search for the last CR or LF and operate only on the trailing line segment.

## Dependencies
Depends on `StreamString.h`, `Stream`, and LLDB byte-order enums.

## Integration Points
Used by diagnostics and formatting code that needs a `Stream` but later reads the produced string, including `Scalar` printing, process table architecture formatting, and list logging.

## Risks
The default constructor uses big-endian byte order, which matters for binary/hex output. `Flush` is a no-op, so callers expecting side effects must use `GetString`. `FillLastLineToColumn` counts bytes, not display columns.

## Test/Build Signals
Tests should cover append behavior, byte counts after clear, empty state, last-line length across LF/CRLF, fill behavior, and inherited endian-sensitive stream output.
