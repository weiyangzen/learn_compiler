# Research: sources/llvm-project/flang/lib/Parser/openmp-utils.cpp

## Purpose

`openmp-utils.cpp` provides shared OpenMP parse-tree utilities used by parsers and later analysis. It extracts common OpenMP nodes from variant-heavy parse-tree structures, normalizes directive and clause names, identifies structured blocks, splits nested allocation constructs, and supplies iterators over executable parts and loop nests.

## Important APIs and Data Structures

- Object accessors: `GetDesignatorFromObj()`, `GetDataRefFromObj()`, `GetArrayElementFromObj()`, `GetObjectSource()`, and `GetArgumentObject()`.
- Directive accessors: `GetOmpDirectiveSpecification()` for `OpenMPConstruct` and `OpenMPDeclarativeConstruct`, implemented through `detail::DirectiveSpecificationScope`.
- Name helpers: `GetUpperName(llvm::omp::Clause, unsigned)` and `GetUpperName(llvm::omp::Directive, unsigned)`.
- Construct extractors: `GetOmp()` for declaration and execution constructs, `GetOmpLoop()`, `GetDoConstruct()`, `FindClause()`, and `GetFortranBlockConstruct()`.
- Structured-block helpers: `GetInnermostExecPart()` and `IsStrictlyStructuredBlock()`.
- Reduction helpers: `GetCombinerExpr()` and `GetInitializerExpr()`.
- Allocation and traversal helpers: `SplitOmpAllocate()`, `ExecutionPartIterator::{step,next,adjust}()`, and `LoopNestIterator::isLoop()`.

## Control Flow

Most routines walk one or two layers of `std::variant` and `common::Indirection` wrappers to find the requested OpenMP or Fortran node. `GetOmpDirectiveSpecification()` visits the OpenMP construct variant and returns the begin directive specification for block-like constructs or the specification itself for directive wrappers.

`GetInnermostExecPart()` repeatedly strips single-entry Fortran `BLOCK` constructs until the innermost executable `Block` is reached. `SplitOmpAllocate()` recursively follows nested `OmpAllocateDirective` nodes at the front of an allocation body, collecting directive pointers and stopping at the first real body statement. `ExecutionPartIterator` advances through executable constructs while stepping into loop bodies and Fortran block constructs as needed.

## Dependencies

The file depends on `flang/Parser/openmp-utils.h`, parse-tree types from included headers, `flang/Parser/tools.h` for unwrapping helpers, Flang common variant/indirection utilities, and LLVM OpenMP name tables. It operates directly on parser AST node shapes defined in `parse-tree.h`.

## Integration Points

OpenMP parsers use these helpers to distinguish strict blocks, reject standalone ordered constructs in block parsing, locate clauses, and reason about Fortran `BLOCK` or `DO` constructs inside OpenMP constructs. Semantic analysis and lowering can use the same utilities to recover directive specifications, object source ranges, loop bodies, and allocation directive stacks without duplicating variant traversal logic.

## Risks

The helpers are tightly coupled to parse-tree variant layouts; adding a new OpenMP construct wrapper can require updating `DirectiveSpecificationScope` or extraction helpers. `GetInnermostExecPart()` and `IsStrictlyStructuredBlock()` intentionally encode a narrow definition of strict structure, so changing Fortran block parsing could affect OpenMP structure checks. Traversal iterators must avoid skipping nested loop bodies or revisiting parent nodes incorrectly.

## Test and Build Signals

Build signals include all helper signatures matching `openmp-utils.h` and parse-tree variant alternatives. Behavioral signals include correct extraction from declaration and execution constructs, accurate source recovery for OpenMP objects, clause lookup by LLVM clause id, strict block recognition, nested allocate splitting, and iterator traversal through Fortran block constructs, OpenMP loop constructs, and plain `DO` constructs.
