# Research: sources/llvm-project/flang/lib/Lower/Mangler.cpp

## Purpose

`Mangler.cpp` converts Fortran semantic symbols, derived type specs, private components, array literals, and generated compiler names into globally unique FIR/internal names. It centralizes how lowering encodes modules, procedures, block construct IDs, common blocks, namelist descriptors, kind-parameterized derived types, and BIND(C) overrides.

## Important APIs/Data Structures

- `ancestors(scope, scopeBlockIdMap)` and `ancestors(symbol, scopeBlockIdMap)` collect module names, host procedure names, and the innermost block construct ID needed for unique names.
- `ScopeBlockIdMap` supplies stable IDs for block construct scopes.
- Public mangling APIs include `mangleName(std::string &, Scope, ScopeBlockIdMap &)`, `mangleName(Symbol &, ScopeBlockIdMap &, bool, bool)`, the overload without a block map, `mangleName(DerivedTypeSpec &, ScopeBlockIdMap &)`, `getRecordTypeFieldName`, `demangleName`, `mangleArrayLiteral`, and `globalNamelistDescriptorName`.
- `fir::NameUniquer` performs the final encoding for generated names, variables, constants, procedures, types, namelist groups, and program entry names.
- `typeToString` encodes array literal element type categories and kinds into compact type IDs.

## Control Flow

`ancestors` walks from the given scope to the global scope, then replays outer-to-inner scopes. It records module names for module scopes, procedure names for subprogram scopes, an empty procedure name for main programs, and the active block ID for block constructs.

`mangleName(Symbol...)` first resolves host/module association through `GetUltimate`. A BIND(C) name, when present, is returned directly. Otherwise the function visits the symbol details. Main programs use the program-entry name; subprograms become procedures, with special handling for external procedures and separate module procedures; procedure pointer and dummy procedure entities are mangled as variables; object and associate entities become constants or variables; namelist groups get namelist-group names; common blocks use semantic common-block naming; procedure bindings and generics forward to their specific symbol. Unsupported detail kinds fall to `TODO_NOLOC` or fatal errors.

`mangleName(DerivedTypeSpec...)` resolves the ultimate type symbol, collects ancestor context, walks ordered type parameter declarations, and appends explicit kind parameter values when available. Nonconstant or unsupported parameterized derived type values hit a TODO.

`getRecordTypeFieldName` leaves public components unchanged, leaves ISO C pointer types unchanged, and prefixes private components with the mangled parent derived type name to avoid collisions.

`mangleArrayLiteral` builds a generated read-only name from shape extents, optional character length, type category/kind or derived name, and appends `null.` for zero-sized literals.

## Dependencies

The file depends on Flang semantic symbol and scope APIs, semantic helper functions such as `IsExternal`, `IsDummy`, `IsPointer`, `IsBindCProcedure`, common block naming, derived type parameter ordering, evaluate integer folding via `ToInt64`, `fir::NameUniquer`, FIR type support, LLVM `StringRef`, `SmallVector`, and fatal/TODO utilities.

## Integration Points

- Lowering uses these names for global FIR symbols, local variables, procedures, derived record types, namelist groups, descriptors, and compiler-generated objects.
- `IO.cpp` depends on the mangling conventions for namelist groups, generated defined-IO tables, and global namelist descriptors.
- Block construct object mangling must be called with a populated `ScopeBlockIdMap`; the overload without a map asserts for block objects except allowed procedure/BIND(C) cases.
- Demangling delegates to `fir::NameUniquer::deconstruct` and only returns the recovered base name portion.

## Risks

- Incorrect ancestor collection or block IDs can produce name collisions across nested scopes or unstable generated names.
- BIND(C) names bypass Fortran scoping, so callers must understand that the external C name has precedence.
- Separate module procedure handling depends on `moduleInterface()` being available when required.
- Parameterized derived type support is incomplete when kind parameter values cannot be converted to constants.
- Generic names without a same-name specific procedure are fatal.
- Private component mangling affects record field names, so changes can impact ABI-like FIR type layout names and downstream references.

## Test/Build Signals

- Build signals include successful compilation against semantics and FIR naming headers.
- Tests should cover module, submodule, internal procedure, main program, block construct, external procedure, BIND(C), procedure pointer, dummy procedure, object, named constant, namelist, common block, generic, and procedure binding cases.
- Derived type mangling tests should include kind parameters and private components, including ISO C `C_PTR`/`C_FUNPTR` exceptions.
- Array literal tests should verify shape/type/character-length naming and zero-sized literal naming.
