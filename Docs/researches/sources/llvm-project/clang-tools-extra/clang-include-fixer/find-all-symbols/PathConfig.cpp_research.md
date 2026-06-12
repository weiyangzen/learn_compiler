# Research: sources/llvm-project/clang-tools-extra/clang-include-fixer/find-all-symbols/PathConfig.cpp

## Purpose
`PathConfig.cpp` implements `getIncludePath`, the helper that turns a `SourceLocation` for a discovered symbol into the include path recorded in the symbol database.

## Important APIs and Data Structures
The function consumes Clang `SourceManager`, `SourceLocation`, and optional `HeaderMapCollector`. It uses `FileID`, `SmallString<256>`, `llvm::StringRef`, and `llvm::sys::path::remove_dots`.

## Control Flow
The implementation walks upward through the include stack while the current file name ends in `.inc`. Invalid locations, main-file locations, and locations without filenames return an empty string. After a non-`.inc` header is found, an optional header map remaps the path, dot components are removed without collapsing `..`, and the cleaned path is returned.

## Dependencies
It depends on `PathConfig.h`, `HeaderMapCollector`, Clang source management, and LLVM path utilities.

## Integration Points
Symbol discovery code can call this before creating `SymbolInfo` entries, so `.inc` implementation fragments and IWYU/private header mappings resolve to includable headers.

## Risks
Path normalization intentionally preserves `..`, so callers must tolerate partially normalized paths. Main-file symbols are ignored. Header remapping is only applied if the collector is supplied.

## Test/Build Signals
Build coverage comes through the `findAllSymbols` library and `find-all-symbols` tool. Useful tests should cover invalid locations, main file declarations, `.inc` include stacks, mapped headers, and dotted path cleanup.
