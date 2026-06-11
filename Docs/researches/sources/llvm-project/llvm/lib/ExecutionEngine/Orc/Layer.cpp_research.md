# Research: sources/llvm-project/llvm/lib/ExecutionEngine/Orc/Layer.cpp

Source group: `group-006335-7e775b2e22d8`
Grouped report: `Docs/researches/groups/group-006335-7e775b2e22d8_research.md`

## `sources/llvm-project/llvm/lib/ExecutionEngine/Orc/Layer.cpp`
Defines the core IR/object layer abstractions and their default materialization units. Important logic includes IR symbol extraction in `IRMaterializationUnit` (including emulated TLS symbol naming and synthetic init-symbol generation), IR discard behavior that converts replaced definitions to `available_externally`, `BasicIRLayerMaterializationUnit` cloning-on-emit support, and object-layer helpers that derive interfaces from object files before constructing `BasicObjectLayerMaterializationUnit`. Integration role is “plumbing layer foundation” used by almost every higher ORC layer; the main study point is how symbol flags and initializer symbols are synthesized here, because later platform code depends on those conventions.
