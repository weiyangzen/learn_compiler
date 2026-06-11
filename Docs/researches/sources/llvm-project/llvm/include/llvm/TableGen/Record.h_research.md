# Research: sources/llvm-project/llvm/include/llvm/TableGen/Record.h

Source group: `group-006239-c3a2f5cdc8ff`
Grouped report: `Docs/researches/groups/group-006239-c3a2f5cdc8ff_research.md`

## `sources/llvm-project/llvm/include/llvm/TableGen/Record.h`
- Purpose: core TableGen object model. It defines the type system (`RecTy` hierarchy), value/AST nodes (`Init` hierarchy), high-level record containers (`RecordVal`, `Record`, `RecordKeeper`), and reference-resolution machinery (`Resolver` subclasses).
- Important symbols:
  - `RecTy` subclasses model TableGen types: `BitRecTy`, `BitsRecTy`, `IntRecTy`, `StringRecTy`, `ListRecTy`, `DagRecTy`, `RecordRecTy`.
  - `Init`/`TypedInit` subclasses model literals, references, operators, DAGs, lists, anonymous defs, field references, etc. Notable families: `BitInit`, `BitsInit`, `IntInit`, `StringInit`, `ListInit`, `DagInit`, `VarInit`, `DefInit`, `FieldInit`, plus operator nodes `UnOpInit`, `BinOpInit`, `TernOpInit`, `CondOpInit`, `FoldOpInit`, `IsAOpInit`, `ExistsOpInit`, `InstancesOpInit`.
  - `RecordVal` stores field metadata: name, type, value, source location, field kind (`FK_Normal`, `FK_NonconcreteOK`, `FK_TemplateArg`), use tracking, reference locations.
  - `Record` represents defs/classes/multiclasses, including inheritance, template args, assertions/dumps, late reference resolution, typed field accessors, and unique IDs.
  - `RecordKeeper` owns all classes/defs/globals, uniqueness state, lookup caches, timers, and derived-definition queries.
- Dependencies/configuration: heavily uses LLVM ADT support (`FoldingSet`, `DenseMap`, `SmallVector`, `TrailingObjects`, `PointerIntPair`, `StringRef`, `SMLoc`) to intern nodes and store variable-sized AST objects efficiently.
- Integration role: this is the central ABI for TableGen parsing, semantic analysis, backend emission, and any utility inspecting `.td` records. `SearchableTable`, `SetTheory`, and backend emitters all depend on these abstractions.
- Risks:
  - Many nodes rely on uniquing and pointer identity; misuse can break caching assumptions.
  - Several classes use `TrailingObjects` and custom delete; sized-delete or incorrect construction would be unsafe.
  - `resolveReferences`/`Fold` behavior is intentionally staged; calling too early vs final resolve changes diagnostics and concreteness.
  - `Record` forbids diamond inheritance by assertion; backends relying on class graphs should not assume arbitrary DAGs.
- Study notes: understand `RecTy`/`Init` first, then `Record`/`RecordKeeper`, then the resolver classes. The `getValueAs*` helpers on `Record` are the main backend-facing convenience API.
