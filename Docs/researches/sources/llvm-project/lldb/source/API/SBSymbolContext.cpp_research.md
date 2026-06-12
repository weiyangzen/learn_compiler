# Research: sources/llvm-project/lldb/source/API/SBSymbolContext.cpp

## Purpose

`SBSymbolContext.cpp` implements the public wrapper for `lldb_private::SymbolContext`. It lets API clients inspect and modify the module, compile unit, function, block, line entry, and symbol that LLDB resolved for an address or lookup.

## Important APIs and Data Structures

- `SBSymbolContext` owns a `std::unique_ptr<SymbolContext>` through `m_opaque_up`.
- Accessors return `SBModule`, `SBCompileUnit`, `SBFunction`, `SBBlock`, `SBLineEntry`, and `SBSymbol`.
- Mutators `SetModule()`, `SetCompileUnit()`, `SetFunction()`, `SetBlock()`, `SetLineEntry()`, and `SetSymbol()` update the private context fields.
- `ref()`/`operator->()` expose the underlying `SymbolContext` to nearby SB implementations.
- `GetParentOfInlinedScope()` resolves the parent symbol context for inlined frames.

## Control Flow

Constructors either create an empty context or clone a supplied `SymbolContext`. Getters instrument the call, ensure a backing context exists, and wrap the requested private pointer or object. Setters write through to the corresponding `SymbolContext` field. Description rendering delegates to `SymbolContext::DumpStopContext()`.

## Dependencies

The file depends on SB wrappers for module, compile unit, function, block, line entry, symbol, stream, and address plus private `Module`, `Function`, `Symbol`, and `SymbolContext` definitions. Instrumentation is used consistently for API tracing.

## Integration Points

Symbol contexts are central exchange objects between `SBTarget` lookup APIs, `SBFrame` frame inspection, `SBSymbolContextList`, breakpoint resolution, and inline-scope navigation. This implementation provides both public wrappers and private references needed by adjacent API files.

## Risks

Setters can create partially populated or inconsistent contexts if clients combine fields from unrelated modules or compile units. Some getters wrap raw private pointers, so validity depends on the lifetime of the owning debug information. Inline-parent resolution depends on a meaningful current-frame PC and symbol context.

## Test/Build Signals

Useful runtime checks include round-tripping each field through setter/getter pairs, valid descriptions for resolved frames, correct inline-parent contexts, and graceful behavior for default-constructed contexts. Build signals come from compatibility with private symbol context and SB wrapper constructors.
