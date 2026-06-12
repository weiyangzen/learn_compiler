# Research: sources/llvm-project/clang-tools-extra/pp-trace/PPCallbacksTracker.h

## Purpose
Declares the tracing `PPCallbacks` subclass used by `pp-trace` to capture preprocessor events in a structured callback log.

## Important APIs/Data Structures
Defines `Argument`, `CallbackCall`, `FilterType`, and `PPCallbacksTracker`. The tracker overrides file, include, module, pragma, macro, and conditional callback hooks and offers overloaded `appendArgument` helpers for Clang/LLVM data types.

## Control Flow
A caller supplies ordered glob filters, an output vector, and a `Preprocessor`. Callback methods call `beginCallback`, append normalized arguments, and leave the accumulated `CallbackCall` records in the caller-owned vector.

## Dependencies
Depends on Clang `PPCallbacks`, `Preprocessor`, `SourceManager`, LLVM `GlobPattern`, `StringMap`, `SmallSet`, and standard strings/vectors.

## Integration Points
Instantiated by `PPTraceAction` and registered with `Preprocessor::addPPCallbacks`; the vector outlives the callback object and is emitted at end of each source file.

## Risks
The class mirrors Clang callback signatures, so API churn in `PPCallbacks` can break overrides. Argument stringification must remain YAML-safe and stable enough for FileCheck tests.

## Test/Build Signals
Compiled in the `pp-trace` target and validated by tests that compare callback names and serialized argument fields.
