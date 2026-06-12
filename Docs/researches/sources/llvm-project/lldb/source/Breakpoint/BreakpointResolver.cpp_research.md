# Research: sources/llvm-project/lldb/source/Breakpoint/BreakpointResolver.cpp

## Purpose

`BreakpointResolver.cpp` implements the abstract resolver base used to turn breakpoint specifications into concrete breakpoint locations. It handles resolver type serialization dispatch, search delegation, source-line match filtering, prologue skipping, offset application, and common location creation.

## Important APIs and Data Structures

- Resolver type names map `FileAndLine`, `Address`, `SymbolName`, `SourceRegex`, `Python`, `Exception`, and `Unknown`.
- Option keys cover address offset, exact match, file/line/column, inlines, language, module/name/regex/script options, search depth, skip prologue, and symbol names.
- Public APIs include `CreateFromStructuredData()`, `WrapOptionsDict()`, `SetBreakpoint()`, `ResolveBreakpoint()`, `ResolveBreakpointInModules()`, `SetSCMatchesByLine()`, `AddLocation()` overloads, and `SetOffset()`.
- `SourceLoc` is a helper for line/column ordering.

## Control Flow

Structured-data creation validates resolver subclass keys, reads the shared offset, dispatches to the appropriate resolver subclass factory, then applies the offset. Search delegation goes through `SearchFilter`. `SetSCMatchesByLine()` optionally lets language plugins filter candidates, partitions symbol contexts by file, selects the closest line or requested column match, removes duplicate blocks, and adds locations. `AddLocation()` applies byte offsets or instruction-count offsets before asking the owning breakpoint to add the final address.

## Dependencies

The file depends on all resolver subclasses, `Breakpoint`, `BreakpointLocation`, `SearchFilter`, `ModuleList`, `Address`, `CompileUnit`, `Function`, `SymbolContext`, `Language`, `Target`, disassembly support through `Target::ReadInstructions`, logging, and structured data.

## Integration Points

Every concrete breakpoint resolver derives from this class. It integrates target searches with resolver callbacks, language-specific line breakpoint filtering, breakpoint location lists, prologue handling, and structured-data persistence.

## Risks

Line/column filtering is subtle and can drop or duplicate locations if symbol contexts are not grouped correctly. Instruction-count offsets require successful disassembly; failures skip location creation. `SetOffset()` does not update already created locations, as noted by the FIXME. Resolver deserialization must stay synchronized with every subclass schema.

## Test/Build Signals

Build signals include resolver subclass linkage and structured-data compilation. Runtime signals include deserializing every resolver type, line breakpoint closest-match behavior, column breakpoint behavior, duplicate lexical block suppression, language plugin filtering, prologue skipping, byte and instruction offsets, and address filter rejection logging.
