# Research: sources/llvm-project/llvm/include/llvm/IR/TypeFinder.h

Source group: `group-006218-9e1e3dc24a2a`
Grouped report: `Docs/researches/groups/group-006218-9e1e3dc24a2a_research.md`

## `sources/llvm-project/llvm/include/llvm/IR/TypeFinder.h`
- Stateful module walker that collects used `StructType`s. It tracks visited constants, metadata, attributes, and types to avoid repeated traversal, stores discovered structs in `StructTypes`, and supports an `OnlyNamed` mode plus vector-like iteration/indexing.
- Dependencies include `DenseSet`, `Attributes.h`, and forward-declared IR classes; integration role is building a complete used-struct inventory for consumers that need type discovery across constants and metadata as well as instructions. Risk is statefulness: callers must manage `run()`/`clear()` correctly, and the output is intentionally restricted to struct types rather than a general type graph.
