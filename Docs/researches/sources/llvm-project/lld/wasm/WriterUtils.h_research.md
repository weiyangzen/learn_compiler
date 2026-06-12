# Research: sources/llvm-project/lld/wasm/WriterUtils.h

## Purpose
Declares wasm writer encoding and formatting helpers shared by the wasm lld writer implementation.

## Important APIs/Data Structures
- Declares primitive byte/LEB/string writers, wasm type/signature/init-expression/limits/import/export writers, and `debugWrite` in debug builds.
- Declares `toString` overloads for wasm value, signature, global, and table types.

## Control Flow
Included by code that builds section bodies. Callers pass an output stream, value, and diagnostic label; implementations append the encoded representation.

## Dependencies
Includes lld common LLVM aliases, LLVM `Twine`, and LLVM object wasm type declarations.

## Integration Points
Provides the common ABI between `Writer.cpp`, `SyntheticSections.cpp`, and any other wasm output code that needs binary encoding.

## Risks
Header declarations must stay synchronized with `WriterUtils.cpp`. Labels are diagnostic only, so callers must still choose the right helper for the wasm grammar.

## Test/Build Signals
Compilation catches signature drift. Linker output tests indirectly validate these helpers across all emitted wasm sections.
