# Research: sources/llvm-project/flang/lib/Semantics/type.cpp

## Purpose
Implements semantic type objects for Flang declarations, especially derived type specifications, parameterized derived type instantiation, intrinsic/character type formatting, bounds, shapes, and declaration type comparison. It is a core semantic layer between parsed declarations, folded expressions, symbol scopes, and later lowering.

## Important APIs/Data Structures
Key objects are `DerivedTypeSpec`, `ParamValue`, `DeclTypeSpec`, `IntrinsicTypeSpec`, `CharacterTypeSpec`, `Bound`, and `ShapeSpec`. Important methods include parameter cooking/evaluation/reevaluation, `Instantiate`, `MatchesOrExtends`, `ComponentWithDefaultInitialization`, `HasDefaultInitialization`, `HasDestruction`, and `AsFortran`. Helper classes `InstantiateHelper` and `ResetHelper` clone PDT scopes, copy symbols, repair component details, and substitute type parameters.

## Control Flow
The file first normalizes raw parameter values into cooked parameter slots, then folds or diagnoses parameter expressions through `SemanticsContext` and `evaluate::FoldingContext`. Instantiation checks whether a derived type scope needs cloning, creates a new scope, maps original symbols to cloned symbols, instantiates components/procs/final bindings, recomputes offsets, and finally formats or compares resulting type specs.

## Dependencies
Depends on semantic scopes/symbols/tools, declaration checking, offset computation, parser character/unparse support, evaluate folding/tools/types, LLVM `ArrayRef`, and raw streams. It reads type parameter metadata from symbols and mutates semantic scopes, so it is tightly coupled to Flang's symbol table invariants.

## Integration Points
Integrated by semantic analysis when resolving declarations, PDT actual parameters, component types, default initialization, finalization, and debug/unparse output. Lowering and diagnostics rely on the resulting `DeclTypeSpec` and `DerivedTypeSpec` objects being fully folded, instantiated, and associated with the correct cloned scope.

## Risks
High risk areas are PDT scope cloning depth, stale `scope_` pointers during clones, incorrect kind/len parameter matching, host-associated parameter substitution, CUDA `USE DEVICE` cloning, default initialization recursion, and equality/formatting changes that alter module files or diagnostics.

## Test/Build Signals
Build signals come from `FortranSemantics` consumers and any semantic unit/regression tests using PDTs, modules, finalization, `-fdebug-unparse-with-symbols`, or module-file generation. Good focused checks are semantics PDT tests, module-file tests, and any lower tests that depend on instantiated component layout.
