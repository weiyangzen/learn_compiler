# Research: sources/llvm-project/lldb/source/Breakpoint/BreakpointResolverFileLine.cpp

## Purpose

`BreakpointResolverFileLine.cpp` implements source file/line breakpoints. It resolves `SourceLocationSpec` objects against compile units, filters imprecise contexts, optionally skips function prologues, deduces source mappings, and creates breakpoint locations at selected line entries.

## Important APIs and Data Structures

- `BreakpointResolverFileLine` stores `m_location_spec`, `m_skip_prologue`, and optional removed source-map prefix.
- APIs include `CreateFromStructuredData()`, `SerializeToStructuredData()`, `FilterContexts()`, `DeduceSourceMapping()`, `SearchCallback()`, `GetDepth()`, `GetDescription()`, and `CopyForBreakpoint()`.
- Structured options include file name, line, column, inline checking, skip-prologue, and exact-match flags.

## Control Flow

Deserialization rebuilds a valid `SourceLocationSpec`. Search scans every compile unit in the current module that passes the filter, resolves matching symbol contexts, updates source realpath statistics, filters contexts that appear to have moved into later functions, attempts automatic source-map deduction, then calls the base `SetSCMatchesByLine()` to select closest line/column matches and add locations. Exact matches skip conservative context filtering.

## Dependencies

The file depends on `CompileUnit`, `Function`, `Block`, `Declaration`, `Module`, `Target`, `SourceLocationSpec`, `RealpathPrefixes`, `SearchFilter`, logging, and resolver base functionality.

## Integration Points

This is the main resolver for `breakpoint set --file --line` style commands and API equivalents. It integrates with source path mapping, target statistics, compile-unit filtering, inline information, and language-aware line breakpoint filtering in the base resolver.

## Risks

Source-line resolution is sensitive to header files included in multiple compile units, moved line entries, inlined functions, path remapping, and exact-match behavior. Automatic source-map deduction can affect future target resolution. Column matching depends on line table quality and can choose unexpected addresses with sparse debug info.

## Test/Build Signals

Build signals include source resolver compilation with symbol and target components. Runtime signals include file/line breakpoints in normal files and headers, exact vs nearest behavior, column breakpoints, inline checking, prologue skipping, source-map deduction stats, realpath prefix stats, and serialization/deserialization.
