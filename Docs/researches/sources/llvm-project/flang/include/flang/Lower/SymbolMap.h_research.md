# Research: sources/llvm-project/flang/include/flang/Lower/SymbolMap.h

## Purpose
`SymbolMap.h` defines the lowering symbol table that maps front-end semantic symbols and component references to FIR/MLIR representations and runtime metadata.

## Important APIs/Data Structures
- `SymbolBox` is a variant over intrinsic values, array boxes, character boxes, mutable boxes, general boxes, FIR variable interfaces, and empty state.
- `ComponentMap` maps cloned `evaluate::Component` keys to `FortranVariableOpInterface` overrides.
- `SymMap` manages scoped stacks of symbol maps, storage descriptors, component override maps, and implied-DO bindings.
- `SymMapScope` is an RAII scope guard for `SymMap`.

## Control Flow
`SymMap` starts with one scope and supports push/pop for nested lowering scopes. Add methods wrap values into the proper `SymbolBox` category and bind them to ultimate symbols unless local locality requires the local symbol. Lookup searches current or selected scope levels; implied-DO bindings are stack based. Component overrides are searched from innermost to outermost scope.

## Dependencies
The header depends on common references, lowering utils, FIR box values/types/variable interfaces, FIR matchers, semantic symbols, MLIR values, LLVM dense maps/small vectors, and optional support.

## Integration Points
All expression and statement lowering consults `SymMap` to find addresses, shapes, character lengths, descriptor boxes, variable definitions, and storage offsets. Host association, OpenMP privatization, vector subscript, and component override lowering all interact with this map.

## Risks
Scope balancing is critical; `popScope` asserts at least one remaining scope. Binding ultimate symbols can hide local locality bugs if callers expect distinct aliases. Component override lookup relies on custom component hashing/equality and cloned storage lifetime.

## Test/Build Signals
Tests should cover scalar/array/character/mutable/box symbols, scope shadowing, implied DO variables, one-level-up lookups for host/OpenMP cases, component overrides, and storage descriptor registration.
