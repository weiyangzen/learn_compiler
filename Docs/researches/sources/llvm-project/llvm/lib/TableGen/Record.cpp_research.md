# Research: sources/llvm-project/llvm/lib/TableGen/Record.cpp

Source group: `group-006396-ec7df90b0588`
Grouped report: `Docs/researches/groups/group-006396-ec7df90b0588_research.md`

## `sources/llvm-project/llvm/lib/TableGen/Record.cpp`
This is the core semantic/value layer for TableGen records. It implements the type system (`RecTy` and subclasses), initializer/value graph (`Init` and many subclasses), record storage (`Record`, `RecordVal`, `RecordKeeper`), uniquing/allocation, and reference resolution/folding.

- Purpose: canonicalize and manipulate TableGen types and values, resolve references/template arguments, instantiate anonymous defs, and provide typed accessors/error reporting for records.
- Important symbols/configuration:
  - `detail::RecordKeeperImpl`: owns the `BumpPtrAllocator`, singleton/shared types (`BitRecTy`, `IntRecTy`, etc.), singleton inits (`UnsetInit`, `true`/`false` bits), and many uniquing pools (`FoldingSet`, `DenseMap`, `StringMap`) for all init/type nodes.
  - Type layer: `BitRecTy`, `BitsRecTy`, `IntRecTy`, `StringRecTy`, `ListRecTy`, `DagRecTy`, `RecordRecTy`, plus `resolveTypes()`.
  - Init layer: concrete/scalar nodes (`UnsetInit`, `BitInit`, `BitsInit`, `IntInit`, `StringInit`, `DefInit`), symbolic/reference nodes (`ArgumentInit`, `VarInit`, `VarBitInit`, `FieldInit`, `VarDefInit`), and operator nodes (`UnOpInit`, `BinOpInit`, `TernOpInit`, `FoldOpInit`, `IsAOpInit`, `ExistsOpInit`, `InstancesOpInit`, `CondOpInit`, `DagInit`).
  - Resolution helpers: `MapResolver`, `RecordResolver`, `TrackUnresolvedResolver`, `HasReferenceResolver`.
  - Record mutation/queries: `Record::resolveReferences`, `VarDefInit::instantiate`, typed getters like `getValueAsString`, `getValueAsDag`, etc.
- Dependencies:
  - Heavy use of LLVM ADTs (`FoldingSet`, `DenseMap`, `StringMap`, `SmallVector`, `ArrayRef`) and allocator infrastructure.
  - Diagnostics go through `PrintFatalError`, `PrintError`, `PrintWarning`.
  - `Regex` is used by `!match` and `!instances`.
- Integration role:
  - This file is the execution engine for TableGen expressions after lexing/parsing.
  - Backends consume `RecordKeeper`/`Record` APIs exposed here; higher-level utilities like set expansion depend on `Init`, `DagInit`, `DefInit`, and typed record access implemented here.
- Risks:
  - Resolution/folding is phase-sensitive: several ops behave differently before vs. during final resolution (`CAST`, `!exists`, `!instances`, anonymous/self references).
  - Many operations hard-fail with diagnostics on malformed input (`!cast`, DAG accessors, division/shift bounds, regex validity, missing fields).
  - `VarDefInit::instantiate()` mutates the `RecordKeeper` by creating and registering anonymous defs; callers must understand that resolution can allocate new records.
  - Pointer-based uniquing/pooling assumes all participating nodes belong to the same `RecordKeeper`; cross-keeper mixing would be invalid.
  - Recursive references are guarded with stacks/caches, but behavior depends on resolvers not bypassing those safeguards.
- Study notes:
  - Start with `RecordKeeperImpl` to understand ownership and interning.
  - Then trace `TypedInit::getCastTo`, `Init::resolveReferences`, and each `Fold()` method; most semantics live there.
  - For dynamic behavior, `VarDefInit::instantiate()` and `Record::resolveReferences()` are the key lifecycle points.
