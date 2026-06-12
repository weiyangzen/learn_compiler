# Research: sources/llvm-project/lldb/include/lldb/Symbol/Variable.h

## Purpose
`Variable.h` declares LLDB's debug variable representation. A `Variable` records name, type, scope, source declaration, valid code ranges, DWARF location expressions, and flags needed to evaluate and display locals, arguments, globals, and static members.

## Important APIs and Data Structures
`Variable` inherits `UserID` and `enable_shared_from_this`. It stores basename `ConstString`, `Mangled` name, `SymbolFileTypeSP`, `ValueType` scope, owner `SymbolContextScope *`, `RangeList` scope ranges, `Declaration`, `DWARFExpressionList`, flags for external/artificial/constant-data/static-member, and optional LLVM tag offset.

Important APIs include dump/declaration output, name and unqualified-name access, name matching by `ConstString` or regex, type and language access, scope/range/flag access, location expression access, tag offset access, location dumping, memory-size calculation, symbol-context calculation, in-scope checks for stack frames or block/address, location validity checks, variable expression path evaluation, autocomplete, and declaration-context/declaration retrieval.

## Control Flow
Symbol-file parsers create variables with a type reference, owning scope, valid address ranges, and location expressions. During expression evaluation or variable display, LLDB checks whether the variable is in scope for the current frame/address, validates its location expression, resolves its type through `SymbolFileType`, and evaluates the location or constant data. Expression-path lookup uses callbacks to resolve variable names into lists and value objects.

## Dependencies
The header depends on declarations, mangled names, DWARF expression lists, completion requests, range maps, `UserID`, LLDB enums/private declarations, memory/vector utilities, and symbol/type/value forward declarations.

## Integration Points
`Variable` is produced by `SymbolFile::ParseVariablesForContext`, collected in `VariableList`, referenced by `SymbolContext`, evaluated by expression/value-object code, and scoped through `SymbolContextScope`. It is central to frame variable display, autocomplete, and expression path resolution.

## Risks
`GetTagOffset` assumes the optional tag exists; callers must check `HasTagOffset`. Location expressions may contain constant data rather than executable DWARF operations, controlled by `m_loc_is_const_data`. Scope ranges and owner scope must agree or variables may appear in the wrong frame. Type resolution through `SymbolFileType` can fail if the backing symbol file/module is gone.

## Test/Build Signals
Tests should cover name matching including mangled/demangled names, scope-range checks, block/address scope checks, location validity, constant-data locations, tag offset presence, expression-path lookup, autocomplete, static-member filtering, and declaration dumping.
