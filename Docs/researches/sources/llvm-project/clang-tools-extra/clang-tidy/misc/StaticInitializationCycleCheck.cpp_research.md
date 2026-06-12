# Research: sources/llvm-project/clang-tools-extra/clang-tidy/misc/StaticInitializationCycleCheck.cpp

## Purpose
Implements a translation-unit check that detects cycles in static variable initialization dependencies, including dependencies mediated by global/static functions.

## Important APIs/Data Structures
`VarUseNode` represents a static variable or function and stores `VarUseRecord` edges. `VarUseGraph` owns nodes plus a synthetic root. `VarUseCollector` and `VarUseGraphBuilder` are `DynamicRecursiveASTVisitor` subclasses that collect references and calls. LLVM `GraphTraits` specializations make the graph usable with `scc_iterator`.

## Control Flow
`shouldIgnoreRef` walks parent nodes to ignore references that do not affect computed values, such as assignment LHS, integer constant expressions, and non-immediately-called lambdas. The builder visits static/global variables and functions, collecting static variable references and global/static function calls. `check` builds the graph from the TU, iterates cyclic SCCs, and `reportCycles` emits a primary diagnostic for a variable-containing SCC plus notes showing one possible dependency cycle.

## Dependencies
Uses clang AST matchers, dynamic recursive AST visitor, parent maps, call graph SCC utilities, LLVM dense maps, pointer sets, and raw string streams.

## Integration Points
Registered as `misc-static-initialization-cycle`; operates from a translation-unit matcher and emits diagnostic notes for dependency edges.

## Risks
The dependency graph is conservative and syntactic; ignored references and lambda handling directly affect false positives/negatives. Only cycles involving at least one variable are reported, not pure function recursion.

## Test/Build Signals
Tests should cover direct variable cycles, function-mediated cycles, assignment LHS ignores, `sizeof`/constant-expression ignores, lambdas called immediately or not, static locals, and note path generation.
