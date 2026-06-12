# Research: sources/llvm-project/lldb/source/Breakpoint/BreakpointResolverFileRegex.cpp

## Purpose

`BreakpointResolverFileRegex.cpp` implements source regex breakpoints. It scans compile-unit source text for matching lines, resolves those lines to symbol contexts, optionally filters by function name, and creates breakpoint locations.

## Important APIs and Data Structures

- `BreakpointResolverFileRegex` stores a `RegularExpression`, exact-match flag, and an unordered set of allowed function names.
- APIs include constructors, `CreateFromStructuredData()`, `SerializeToStructuredData()`, `SearchCallback()`, `GetDepth()`, `GetDescription()`, `CopyForBreakpoint()`, and `AddFunctionName()`.
- Structured options include regex text, exact-match flag, and optional symbol/function name array.

## Control Flow

Deserialization validates regex and exact-match fields, then optionally reads a names array. Search requires a target and compile unit, asks the target `SourceManager` for matching line numbers, resolves each matching line in the compile unit, filters symbol contexts whose demangled function names are not in the allowed set, and delegates selected contexts to the base line-matching helper with prologue skipping enabled.

## Dependencies

The file depends on `RegularExpression`, `SourceManager`, `CompileUnit`, `Target`, `Mangled`, `SourceLocationSpec`, `SymbolContextList`, structured data, and resolver base functionality.

## Integration Points

This resolver backs source-regex breakpoint commands and APIs. It integrates source text scanning with compile-unit line resolution and optional function-name filtering before producing standard breakpoint locations.

## Risks

Regex breakpoints depend on source availability through `SourceManager`. Function-name filtering uses demangled names without arguments, so overloads or language-specific names can be ambiguous. Serialization writes the function-name array under the line-number option key in this implementation, which looks inconsistent with deserialization and is a persistence risk.

## Test/Build Signals

Build signals include regex resolver compilation with source manager and symbol APIs. Runtime signals include regex breakpoint placement, exact-match behavior, missing-source behavior, function-name filtering, multiple line matches, serialization/deserialization of regex and names, and prologue-skipped location addresses.
