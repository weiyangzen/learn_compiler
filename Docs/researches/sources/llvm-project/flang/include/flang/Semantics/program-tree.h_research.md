# Research: sources/llvm-project/flang/include/flang/Semantics/program-tree.h

## Purpose
Defines `ProgramTree`, Flang's tree representation of parsed program units and their contained subprograms. It gives semantic passes a stable hierarchy over main programs, modules, submodules, subprograms, block data, entries, and generic specs.

## Important APIs/Data Structures
`ProgramTree::Kind` classifies node kind. `Stmt` is a variant of introducing statement pointers. Build APIs accept parser program-unit variants and return either a saved tree or optional node. Nodes store a name, specification part, optional execution part, child list, `ENTRY` statements, generic specs, associated `Scope`, binding spec, and end-statement source.

## Control Flow
Static `Build` functions translate parse-tree program units into a `ProgramTree`, recursively adding child nodes via `AddChild`. Later semantic passes set scopes, binding specs, statement/end-statement pointers, and resolved-state flags.

## Dependencies
Depends on `symbol.h`, parser parse-tree declarations, list and variant support. `SemanticsContext` owns persisted top-level trees.

## Integration Points
Used by semantic resolution to map program-unit parse nodes to scopes and symbols. `SubprogramNameDetails` in `symbol.h` references `ProgramTree` nodes for module/internal procedure discovery.

## Risks
The tree stores references and pointers into parser nodes; it depends on parse-tree lifetime managed by `SemanticsContext`. Incorrect `Build` handling can orphan contained subprograms or lose binding/entry information.

## Test/Build Signals
Semantic tests involving contained procedures, modules/submodules, separate module procedures, `ENTRY`, generic specs, and block data exercise the tree. Build failures usually surface if parser node variants change.
