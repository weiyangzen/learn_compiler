# Research: sources/llvm-project/lldb/source/Symbol/SymbolContext.cpp

## Purpose
`SymbolContext.cpp` implements the aggregate context LLDB uses to describe a target/module/compile-unit/function/block/line/symbol/variable match. It also provides stop-context formatting, context comparison, range extraction, language inference, inline-parent reconstruction, type-result sorting by scope, global data symbol selection, specifier matching, and `SymbolContextList` collection behavior.

## Important APIs/Data Structures
- `SymbolContext` stores `TargetSP`, `ModuleSP`, `CompileUnit *`, `Function *`, `Block *`, `LineEntry`, `Symbol *`, and `Variable *`.
- `DumpStopContext` and `GetDescription` format user-visible context.
- `GetResolvedMask`, equality helpers, `GetAddressRange`, `GetLanguage`, and `GetFunctionName` expose resolved state.
- `GetParentOfInlinedScope` reconstructs caller context for inlined frames.
- `SortTypeList` prioritizes type matches by block, function, compile unit, module, then remainder.
- `SymbolContextSpecifier` stores user constraints for module/file/line/function/class/address matching.
- `SymbolContextList` stores contexts, supports uniqueness, and can merge symbol-only entries into function contexts.

## Control Flow
Stop-context dumping prints module, then function or symbol, then offsets and line information. If the current block is inlined, it reports inline information and can recursively print parent frames. Inline-parent resolution walks from the containing inlined block to its parent, computes a caller line entry from inline call-site metadata, and reports warnings if the address is not in the inline block range.

Specifier matching checks target, module, file/inline declaration, line bounds, and function or inline-function name. Address matching resolves a temporary `SymbolContext` from the target image list and then reuses the same matcher.

`FindBestGlobalDataSymbol` searches the current module first and then all target images. It filters acceptable data/runtime/ObjC/absolute symbols, handles synthesized demangled names carefully, follows re-exported symbols recursively, prefers a single external match over internal matches, and reports ambiguity through `Status`.

## Dependencies
The file depends on `Address`, `Debugger`, `DemangledNameInfo`, `Module`, `ModuleSpec`, `Host`, `Block`, `CompileUnit`, `ObjectFile`, `Symbol`, `SymbolFile`, `SymbolVendor`, `Variable`, `Language`, `Target`, logging, `Stream`, and `StreamString`.

## Integration Points
Module and target lookup APIs fill contexts. Breakpoint, expression, stack, and symbol commands consume stop-context descriptions, ranges, and specifier matching. `Symtab::SymbolIndicesToSymbolContextList` appends symbol contexts here. Type lookup uses `SortTypeList` to make scoped results more useful.

## Risks
- Inline handling depends on block range and call-site metadata; malformed debug info can produce missing parent contexts or warnings.
- `SymbolContextSpecifier::GetDescription` uses equality checks on bitmask values in several places, so combined specifier descriptions may omit parts.
- `AddressMatches` assumes `m_target_sp` is present when no explicit address range is stored.
- Global data symbol selection intentionally treats multiple external or internal matches as errors; callers must surface `Status`.
- `SymbolContextList::AppendIfUnique` mutates an existing context to attach a symbol to a function, so equality and ordering assumptions matter.

## Test/Build Signals
Tests should cover stop-context formatting with functions, symbols, and inlined frames; range extraction by line/block/function/symbol; specifier matching for inline and non-inline file/function cases; global-data ambiguity and re-export recursion; type sorting by scope; and symbol-context-list merge behavior.
