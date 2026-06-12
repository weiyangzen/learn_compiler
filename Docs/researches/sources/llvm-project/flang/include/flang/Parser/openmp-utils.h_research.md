# Research: sources/llvm-project/flang/include/flang/Parser/openmp-utils.h

## Purpose
Declares common helpers for inspecting OpenMP parse-tree nodes, extracting directives, clauses, object lists, loop bodies, combiner/initializer expressions, and iterating execution-part constructs with OpenMP-aware structure rules.

## Important APIs/Data Structures
- `addr_if()` returns a pointer to an engaged `std::optional` value or `nullptr`.
- Object helpers extract `Designator`, `DataRef`, `ArrayElement`, source ranges, and argument objects from OpenMP parse-tree variants.
- `GetOmpDirectiveSpecification()` retrieves the directive specification from executable or declarative OpenMP constructs.
- `GetOmpDirectiveName()` is a template facade over `DirectiveNameScope`, recursively handling wrappers, tuples, unions, indirections, sections, and block constructs.
- `GetUpperName()` returns version-aware uppercase OpenMP clause or directive names.
- `GetOmp()`, `GetOmpLoop()`, `GetDoConstruct()`, `FindClause()`, and `GetFirstArgument<T>()` expose common parse-tree searches.
- `OmpAllocateInfo` and `SplitOmpAllocate()` describe splitting allocate directives from their body construct.
- `ExecutionPartIterator`, `ExecutionPartRange`, `LoopNestIterator`, `BlockRange`, and `LoopRange` provide structured iteration over execution-part blocks.

## Control Flow
- Template extractors use parse-tree traits (`WrapperTrait`, `TupleTrait`, `UnionTrait`, `ConstraintTrait`) to recursively find directive names or object lists in heterogeneous parse-tree nodes.
- `GetFirstArgument<T>()` scans directive arguments and returns the first variant alternative of the requested type.
- `ExecutionPartIterator` maintains a stack of construct ranges; `adjust()` skips illegal positions such as transparent block wrappers, while `step()` descends into loops and `next()` skips over them.
- `LoopNestIterator` builds on `ExecutionPartIterator` and advances until the current execution construct is a loop.

## Dependencies
- Depends on `parse-tree.h` for OpenMP and execution-part node definitions.
- Uses Flang common indirection and template trait utilities.
- Uses LLVM OpenMP enum definitions and `llvm::iterator_range`.
- Uses standard tuple, variant, optional, vector, type-trait, and iterator facilities.

## Integration Points
- Shared by parser, semantic analysis, and lowering code that need structural OpenMP queries without duplicating parse-tree traversal logic.
- Directive-name extraction is coupled to parse-tree wrapper/tuple/union conventions and LLVM OpenMP directive IDs.
- Block and loop ranges support analyses that need to treat Fortran `BLOCK` constructs as transparent while respecting OpenMP loop constructs.

## Risks
- Template recursion assumes parse-tree trait annotations are accurate; missing traits can make helpers silently return unknown names or null object lists.
- `DirectiveNameScope::GetFromTuple()` asserts when more than one concrete directive name is found, so malformed or newly shaped tuples can fail debug builds.
- Iterator validity depends on the underlying `Block` lifetime and on keeping the stack synchronized with nested constructs.
- OpenMP version-specific naming in `GetUpperName()` must track LLVM OpenMP table updates.

## Test/Build Signals
- Build signals include successful instantiation of template helpers for all OpenMP clause and construct variants.
- Tests should cover object extraction, directive-name extraction for sections and block constructs, clause lookup, allocate splitting, and loop/body discovery.
- Iterator tests should cover stepping into versus over loops, transparent `BLOCK` handling, invalid end-iterator equality, and `LoopRange` filtering.
