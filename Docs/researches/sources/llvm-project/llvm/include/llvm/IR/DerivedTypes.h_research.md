# Research: sources/llvm-project/llvm/include/llvm/IR/DerivedTypes.h

Source group: `group-006201-4a97a4694ce2`
Grouped report: `Docs/researches/groups/group-006201-4a97a4694ce2_research.md`

## `sources/llvm-project/llvm/include/llvm/IR/DerivedTypes.h`
Purpose: declares LLVM IR “derived” type classes layered on `Type`: integers/bytes, functions, structs, arrays, vectors, pointers, and target extension types. Most constructors are uniquing factories, so identity and caching are context-driven.

Important symbols/configuration: `IntegerType` and `ByteType` store bit width in `SubclassData`; `FunctionType` stores return type in `ContainedTys[0]` plus params/vararg bit; `StructType` packs state into `SCDB_*` flags for body/packed/literal/sized/scalable-target-ext properties; `VectorType` abstracts fixed vs scalable vectors via `ElementCount`; `PointerType` is explicitly moving toward opaque pointers, with pointee-based `get()` deprecated; `FunctionCallee` is the transition helper away from `PointerType::getElementType()`.

Dependencies/integration: tightly coupled to `Type`, `LLVMContext`, `Value`, `APInt`, `Error/Expected`, and `TypeSize`. This header is the API surface used throughout IR construction, type validation, DataLayout-sensitive code, and opaque-pointer migration.

Risks: many APIs assert preconditions rather than returning errors (`getTruncatedType`, vector halving, index bounds). `StructType` recursion/sizedness rules are subtle, especially around opaque identified structs and scalable vectors. `TargetExtType` is intentionally opaque to most target-independent code, so misuse usually comes from assuming layout or legality beyond `hasProperty()`/`getLayoutType()`.

Study notes: track which types are uniqued structurally (`IntegerType`, literal structs, arrays/vectors/pointers) versus identified (`StructType::create`). Also note the inline `Type::*` forwarding helpers here; they reveal which `Type` queries are just thin casts to specific subclasses.
