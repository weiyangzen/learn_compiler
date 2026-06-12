# Research: sources/llvm-project/lld/wasm/WriterUtils.cpp

## Purpose
Implements low-level WebAssembly binary encoding helpers and stringification helpers used by wasm lld writer and synthetic sections.

## Important APIs/Data Structures
- `toString` overloads format `ValType`, `WasmSignature`, `WasmGlobalType`, and `WasmTableType`.
- `writeUleb128`, `writeSleb128`, `writeBytes`, `writeStr`, `writeU8`, `writeU32`, `writeU64`, and type-specific writers emit wasm binary primitives.
- `writeSig`, `writeInitExpr`, `writeLimits`, `writeGlobalType`, `writeTableType`, `writeImport`, `writeCompactImport`, and `writeExport` serialize structured wasm records.

## Control Flow
Higher-level writer code calls these helpers while constructing raw section bodies. The helpers optionally log offsets under LLVM debug, then append encoded bytes to a `raw_ostream`. Structured writers dispatch on wasm external kinds or opcodes and call fatal on unsupported values.

## Dependencies
Uses `WriterUtils.h`, lld error handling, LLVM string utilities, debug support, endian streams, LEB128 encoding, and wasm constants/types.

## Integration Points
Used pervasively by `SyntheticSections.cpp` and `Writer.cpp` to ensure consistent encoding. `toString` helpers also support diagnostics and logging for symbol/type handling.

## Risks
Incorrect encoding here corrupts every emitted wasm section. `writeInitExpr` asserts non-extended init expressions, so extended-const users must hand-emit instruction sequences where needed. `writeCompactImport` omits module name by design and must only be used inside compact import grouping.

## Test/Build Signals
Signals include wasm object validation, lld binary-output tests, debug logging checks, and tests for import/export/table/global/memory encoding including memory64 and page-size flags.
