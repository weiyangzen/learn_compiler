# Research: sources/llvm-project/lldb/source/Plugins/ObjectFile/Breakpad/BreakpadRecords.h

## Purpose
This header declares the Breakpad text-record data model used by LLDB to parse Breakpad symbol files.

## Important APIs/data structures
`Record` defines record kinds and `classify`. Derived value types represent `MODULE`, `INFO`, `FILE`, `FUNC`, `INLINE`, `INLINE_ORIGIN`, line records, `PUBLIC`, `STACK CFI`, and `STACK WIN`. Each record type exposes a static `parse` method, fields matching Breakpad syntax, equality operators, and stream formatting declarations.

## Control flow
Consumers classify or directly parse individual lines into optional strongly typed records. Parsed records retain `StringRef` names/rules into the source text, so object lifetime of the backing Breakpad buffer matters.

## Dependencies
The header depends on LLDB `UUID` and address types, LLVM `StringRef`, `Triple`, formatting support, and `std::optional`.

## Integration points
The declarations are shared by `ObjectFileBreakpad` and Breakpad symbol parsing. They translate textual Breakpad data into LLDB-friendly architecture, UUID, address, line, symbol, and unwind concepts.

## Risks
Because many fields are `StringRef`, callers must not parse from temporary strings that disappear. Stack Win support is intentionally narrow. Constructor kind initialization for function/public records should be watched if future code relies on `getKind()` from parsed instances.

## Test/build signals
Compilation validates parser declarations against implementation. Tests should cover every `parse` method and ensure `operator<<` output remains compatible with expected Breakpad syntax.
