# Research: sources/llvm-project/flang/include/flang/Semantics/tools.h

## Purpose
Declares canonical semantic predicates, lookup utilities, expression helpers, procedure classifiers, derived-type component iterators, storage-association queries, label enforcement, and warning helpers used across Flang semantic checks.

## Important APIs/Data Structures
Major APIs include scope finders, module/pure/OpenACC lookup, interface/subprogram/binding lookup, defined assignment/operator checks, association predicates, object/type predicates, CUDA queries, accessibility checks, image-control statement helpers, derived-type instantiation/clone helpers, `GetExprHelper`, `ClassifyProcedure`, `GetStorageAssociations`, `ComponentIterator<ComponentKind>`, label checking via `LabelEnforce`, and defined-I/O/common-block helpers.

## Control Flow
Most functions are declarations. Inline helpers inspect symbol attrs/details. `GetExprHelper` recursively unwraps parser wrappers to find typed expressions. `ComponentIterator` maintains a component path stack and incrementally traverses derived-type components according to the selected component kind.

## Dependencies
Depends on parser parse tree/message types, evaluate expression/shape/type/variable utilities, semantic attrs/expression/context, Fortran support, LLVM `ArrayRef`, and function objects.

## Integration Points
Semantic checkers include this header to avoid duplicating specification predicates. It bridges parser typed expressions, symbol metadata, derived-type traversal, CUDA/OpenACC/OpenMP state, and diagnostics.

## Risks
This header concentrates language-rule knowledge; stale predicates can affect many diagnostics. Component traversal order is specification-sensitive and documented with intentional deviations for structure constructors.

## Test/Build Signals
Broad semantic tests cover procedure classification, accessibility, pure-procedure restrictions, derived-type components/finality, CUDA attributes, image-control statements, label branches, storage association, and expression constant extraction.
