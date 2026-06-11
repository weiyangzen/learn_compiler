# Research: sources/llvm-project/llvm/lib/FuzzMutate/OpDescriptor.cpp

Source group: `group-006342-a98abfa2a7d5`
Grouped report: `Docs/researches/groups/group-006342-a98abfa2a7d5_research.md`

## `sources/llvm-project/llvm/lib/FuzzMutate/OpDescriptor.cpp`
- Purpose: constant-generation utilities used by mutation source predicates/builders.
- Important symbols:
  - `UseUndef`: hidden runtime switch `-use-undef` controlling whether undef values may be generated for otherwise unsupported types.
  - `makeConstantsWithType(Type *, std::vector<Constant*>&)`: emits a curated constant set by type class.
  - overload returning `std::vector<Constant *>` is the convenience wrapper.
- Dependencies: LLVM constant/value classes and command-line option support.
- Integration role: feeds `SourcePred::generate`-style workflows with seed constants for `RandomIRBuilder::newSource` and aggregate/vector index helpers in `Operations.cpp`.
- Risks:
  - defaulting to `PoisonValue` for non-int/non-float/non-vector types can produce semantically explosive inputs;
  - enabling `undef` expands behavioral nondeterminism.
- Study notes: integer constants intentionally include boundary values and a middle bit-set pattern; floating constants include `Inf` and `NaN`, which directly stress fast-math and compare behavior.
