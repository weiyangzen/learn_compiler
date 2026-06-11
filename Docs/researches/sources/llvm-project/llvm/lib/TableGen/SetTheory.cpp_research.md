# Research: sources/llvm-project/llvm/lib/TableGen/SetTheory.cpp

Source group: `group-006396-ec7df90b0588`
Grouped report: `Docs/researches/groups/group-006396-ec7df90b0588_research.md`

## `sources/llvm-project/llvm/lib/TableGen/SetTheory.cpp`
This file implements a small evaluator for DAG-based set expressions that produce ordered sets of `Record*`.

- Purpose: evaluate TableGen set expressions and expandable defs into ordered unique collections for backends.
- Important symbols/configuration:
  - `SetTheory::Operator` and `SetTheory::Expander` are the two extension points.
  - Built-in operators registered in `SetTheory::SetTheory()`: `add`, `sub`, `and`, `shl`, `trunc`, `rotl`, `rotr`, `decimate`, `interleave`, `sequence`.
  - `FieldExpander` expands a def by evaluating one named field as a set expression.
  - `evaluate()` dispatches on `DefInit`, `ListInit`, or `DagInit`.
  - `expand()` memoizes expansions in `Expansions` and selects an expander by superclass name.
- Dependencies:
  - Relies directly on `Record.h` classes (`Record`, `RecordKeeper`, `DagInit`, `DefInit`, `ListInit`, `IntInit`, `StringInit`).
  - Uses TableGen diagnostics for argument/type errors.
- Integration role:
  - This is a backend utility layer: defs can either be atomic set elements or “expandable” containers interpreted via class-specific expanders.
  - Operator names are matched by the DAG operator record’s name, so the parser/record system provide the syntax tree and this file provides execution semantics.
- Risks:
  - Operator validation is strict and mostly fatal: wrong arity, wrong operand type, out-of-range `sequence` bounds, or unknown operators abort processing.
  - `expand()` breaks recursive expansion by creating an empty cached entry before recursive evaluation; that avoids infinite recursion but means recursive definitions resolve through partially populated cache state.
  - Expander dispatch is based on superclass names and iteration order of `getSuperClasses()`, so ambiguous class hierarchies may depend on superclass ordering.
  - `sequence` assumes defs exist for every formatted name in range and reevaluates each result via `expand()`.
- Study notes:
  - Read `evaluate()` first; it defines the accepted expression shapes.
  - Then inspect the built-in operator structs to understand the available set algebra and ordering behavior.
  - Finally trace `expand()` to see how class-based expansion plugs into normal def handling.
