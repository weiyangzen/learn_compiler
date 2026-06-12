# Research: sources/llvm-project/flang/include/flang/Optimizer/Support/LazySymbolTable.h

## Purpose
`LazySymbolTable.h` defines a helper that builds an MLIR symbol table only on first lookup, avoiding repeated linear symbol walks during module traversals.

## Important APIs/data structures
The central class is `fir::LazySymbolTable`. It stores an optional `std::unique_ptr<mlir::SymbolTable>` and the enclosing `mlir::ModuleOp`. APIs are the constructor from any operation, `build`, templated `lookup<T>`, and `lookupSymbol(mlir::SymbolRefAttr)`.

## Control flow
The constructor finds the module from the provided operation. The first lookup calls `build`, which constructs the symbol table if it does not already exist. Later lookups reuse the cached table.

## Dependencies
It depends on MLIR builtin ops and symbol table support.

## Integration points
Passes that walk modules and repeatedly resolve symbols can use this helper to avoid pseudo-quadratic behavior.

## Risks
The cached symbol table can become stale if the module's symbols are mutated after it is built. `lookupSymbol` uses only the root reference of a `SymbolRefAttr`, so nested symbol semantics require care.

## Test/build signals
Unit tests should cover lookup from module and nested operation constructors, null attributes, missing symbols, typed lookup, and behavior after symbol mutation if clients rely on it.
