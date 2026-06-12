# Research: sources/llvm-project/lldb/include/lldb/lldb-enumerations.h

## Purpose
Defines LLDB's broad set of public/internal enumerations for process state, launch flags, formats, languages, value types, trace events, command requirements, completions, and many other debugger concepts.

## Important APIs/Data Structures
The file declares bitmask support macros, then enums such as `StateType`, `LaunchFlags`, `RunMode`, `ByteOrder`, `Encoding`, `Format`, `DescriptionLevel`, `ValueType`, `DynamicValueType`, `LanguageType`, `TraceEvent`, `TraceItemKind`, `CompletionType`, and `DILMode`.

## Control Flow
There is no algorithmic flow; these values become switch inputs, serialized API values, and bitmask fields throughout LLDB.

## Dependencies
Uses LLVM bitmask enum support when available and plain enum definitions otherwise.

## Integration Points
This header is a central ABI/API contract for LLDB core, plugins, command interpreter, SB API, trace infrastructure, and ValueObject formatting.

## Risks
Changing numeric values can break serialized state, API compatibility, remote protocol assumptions, and switch exhaustiveness. New enum values require updates in formatters, parsers, and helper functions.

## Test/Build Signals
Broad build coverage detects missing switch handling. API tests should verify stable names/values where exposed, command behavior for formats/completions, and DIL mode selection.
