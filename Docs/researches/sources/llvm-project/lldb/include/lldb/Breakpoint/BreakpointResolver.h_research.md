# Research: sources/llvm-project/lldb/include/lldb/Breakpoint/BreakpointResolver.h

## Purpose
Declares the abstract resolver that converts a logical breakpoint request into concrete breakpoint locations. It is a `Searcher` paired with a `SearchFilter`.

## Important APIs/Data Structures
`BreakpointResolver` stores a weak pointer to its breakpoint, an address/instruction offset, offset mode, and a subclass ID. APIs include `SetBreakpoint`, `SetOffset`, `ResolveBreakpoint`, `ResolveBreakpointInModules`, serialization factory/wrapping, resolver type name conversions, `OverridesResolver`, `CopyForBreakpoint`, `SetSCMatchesByLine`, and protected `AddLocation`.

## Control Flow
`Breakpoint` invokes resolver resolution over the target or a module list. The search filter drives `SearchCallback` at the resolver's requested search depth, and the resolver calls `AddLocation` for matches after applying offsets and line/prologue filtering.

## Dependencies
Depends on `Breakpoint`, `Address`, `SearchFilter`, `ConstString`, `FileSpec`, `RegularExpression`, `StructuredData`, `SymbolContextList`, and target/module abstractions.

## Integration Points
Concrete resolver subclasses implement address, file/line, regex, name, scripted, and exception-style breakpoint requests. Serialization uses resolver type names to persist and restore breakpoint behavior.

## Risks
Resolver ownership is weak and requires `SetBreakpoint` before resolution. Offset interpretation as bytes versus instruction count affects all produced addresses. Serialization enum/string mappings must stay synchronized.

## Test/Build Signals
All breakpoint setting modes exercise this base class. Tests should cover offset handling, prologue skipping, structured-data round trips, resolver copying, and module-scoped resolution.
