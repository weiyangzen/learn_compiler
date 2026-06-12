# Research: sources/llvm-project/lldb/include/lldb/Utility/Stream.h

## Purpose
`Stream` is LLDB's abstract formatted-output base class. It tracks byte order, dump flags, indentation, byte counts, color highlighting, raw ostream forwarding, and many numeric/string formatting helpers.

## Important APIs/Data Structures
`Stream` defines dump flags, `HighlightSettings`, and `ByteDelta`. Public APIs include `Flush`, `Write`, byte-count access, character/string output, raw hex and numeric output, pointer output, `operator<<` overloads, `PutCString`, `PutCStringColorHighlighted`, `EOL`, flags access, indentation helpers, `Offset`, printf-style formatting, quoted strings, ULEB/SLEB output, and `AsRawOstream`. Subclasses implement `WriteImpl`. `RawOstreamForward` adapts LLDB `Stream` to `llvm::raw_ostream`. Free helpers dump addresses and address ranges.

## Control Flow
Callers use formatting helpers or `operator<<`, which ultimately call `Write` and subclass `WriteImpl`. `Write` increments the written-byte counter. Indentation helpers manage a numeric indent level, and `RawOstreamForward` forwards LLVM raw output into the same stream.

## Dependencies
The header depends on `Flags`, LLDB defines/enumerations, LLVM `StringRef`, `FormatVariadic`, `raw_ostream`, and standard cstdarg/cstddef/cstdint/type_traits.

## Integration Points
Many LLDB dump, command, log, diagnostic, and packet-formatting classes derive from or consume `Stream`. `StreamString`, `StreamBuffer`, `StreamTee`, and `StreamGDBRemote` are concrete or specialized stream users.

## Risks
Subclasses must implement `WriteImpl` correctly and consistently return bytes written. Numeric insertion operators for integer types are deleted to force explicit formatting choices, which can surprise users but avoids accidental ambiguous output. printf-style APIs carry format-string risk.

## Test/Build Signals
Tests should cover byte counting, indentation scopes, numeric formatting, raw hex output, color highlighting, raw ostream forwarding, LEB output, and subclass write behavior. Build failures affect broad output infrastructure.
