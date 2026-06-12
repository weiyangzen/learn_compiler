# Research: sources/llvm-project/clang-tools-extra/pp-trace/PPCallbacksTracker.cpp

## Purpose
Implements callback capture and argument stringification for the `pp-trace` tool.

## Important APIs/Data Structures
Implements every override declared in the header plus helper overloads for tokens, locations, ranges, modules, macros, file entries, macro arguments, and enum tables.

## Control Flow
A callback enters through `beginCallback`, which applies ordered glob filters and either suppresses output or pushes a `CallbackCall`. Each override appends named arguments in a deterministic order. Helper methods quote paths, normalize backslashes, format locations, and render macro arguments safely.

## Dependencies
Uses `clang/Basic/FileManager.h`, `clang/Lex/MacroArgs.h`, LLVM raw streams, `llvm::replace`, and source-manager APIs.

## Integration Points
Feeds `PPTrace.cpp` with a vector of callback records that are emitted as YAML-like documents in `EndSourceFileAction`.

## Risks
Some enum string tables assume values match Clang enum ordering. `getSourceString` relies on range endpoints in the same buffer. Output stability is tightly coupled to Clang spelling and location behavior.

## Test/Build Signals
Validated by building `pp-trace` and running lit tests that exercise filters, path normalization, macro args, and callback coverage.
