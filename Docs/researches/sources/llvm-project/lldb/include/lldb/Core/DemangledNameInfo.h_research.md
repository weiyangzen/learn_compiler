# Research: sources/llvm-project/lldb/include/lldb/Core/DemangledNameInfo.h

## Purpose
`DemangledNameInfo.h` records source ranges for meaningful parts of a demangled function name and provides a tracking output buffer for LLVM's Itanium demangler. It supports later consumers that need basename, scope, arguments, template arguments, qualifiers, prefixes, or suffixes without reparsing the demangled string.

## Important APIs/Data Structures
`DemangledNameInfo` contains `[start, end)` pairs for basename, template arguments, scope, arguments, qualifiers, name qualifiers, prefix, and suffix. `has*` helpers report whether each range is present. `TrackingOutputBuffer` subclasses `llvm::itanium_demangle::OutputBuffer`, overrides `printLeft`/`printRight`, tracks function-printing depth, and finalizes ranges while demangler nodes print.

## Control Flow
An Itanium demangle tree is printed through `TrackingOutputBuffer`. As nodes such as `FunctionType`, `FunctionEncoding`, `NestedName`, and `NameWithTemplateArgs` enter and leave printing, helper methods update ranges only when `shouldTrack()` and `canFinalize()` allow it. Nested function types are counted to avoid recording ranges from inner signatures as top-level name metadata.

## Dependencies
The file depends on LLVM Demangle internals: `ItaniumDemangle.h`, `Utility.h`, `OutputBuffer`, demangler node types, and `ScopedOverride`.

## Integration Points
`Mangled` stores optional `DemangledNameInfo` and can expose basename or formatted function-name fragments through `FormatEntity`.

## Risks
Range validity uses `>=` for many optional ranges, so an empty but present range is distinct from an absent one. This API is coupled to LLVM demangler node shape and print ordering.

## Test/Build Signals
Tests should demangle representative C++ names with scopes, templates, cv/ref qualifiers, nested function pointers, and empty optional sections. Build failures may indicate LLVM demangler API changes.
