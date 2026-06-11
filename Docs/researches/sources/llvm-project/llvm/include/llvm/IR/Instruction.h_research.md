# Research: sources/llvm-project/llvm/include/llvm/IR/Instruction.h

Source group: `group-006203-eebdd3109a4a`
Grouped report: `Docs/researches/groups/group-006203-eebdd3109a4a_research.md`

## `sources/llvm-project/llvm/include/llvm/IR/Instruction.h`

- Purpose: declares the core `Instruction` base class, its insertion/movement semantics in `BasicBlock`, metadata/debug-info interfaces, opcode classification, IR flags, side-effect queries, structural equivalence helpers, and generated opcode enums.
- Important symbols:
  - `InsertPosition`: abstraction over insertion points; wraps `BasicBlock` instruction iterators and supports null/end-style construction.
  - `Instruction`: derives from `User` and intrusive list node, making every instruction both a value user and a basic-block list element.
  - `succ_iterator` / `const_succ_iterator`: typed successor iteration over terminator operands.
  - Metadata/debug support: `DbgLoc`, `MetadataIndex`, `Order`, `DebugMarker`, plus APIs for cloning/adopting/dropping debug records and manipulating metadata attachments.
  - Opcode classification APIs: `isTerminator`, `isUnaryOp`, `isBinaryOp`, `isCast`, `isFuncletPad`, `isSpecialTerminator`, `isShift`, `isBitwiseLogicOp`, etc.
  - Flag APIs: wrap flags (`nuw`, `nsw`), `exact`, `nneg`, fast-math flags, and umbrella helpers like `copyIRFlags`, `dropPoisonGeneratingAnnotations`, `dropUBImplyingAttrsAndMetadata`.
  - Motion/lifetime APIs: `removeFromParent`, `eraseFromParent`, `insertBefore/After`, `moveBefore/After`, `moveBeforePreserving`, `comesBefore`, `getInsertionPointAfterDef`.
  - Semantic queries: memory access, atomic/volatile/synchronizing behavior, throw/side-effect checks, safety-to-remove, equivalence checks.
  - Generated enums: `TermOps`, `UnaryOps`, `BinaryOps`, `MemoryOps`, `CastOps`, `FuncletPadOps`, `OtherOps`, all sourced from `Instruction.def`.
- Dependencies/configuration:
  - Depends on `Value`, `User`, intrusive list support, metadata/debug types, `AtomicOrdering`, and bitfield helpers.
  - Uses `Value::SubclassData` as a 16-bit packed storage area for subclasses; helper templates centralize bitfield access.
  - Many behaviors are declaration-only here via `LLVM_ABI`, so this file exposes contract and invariants more than implementation.
- Integration role:
  - This is the base contract every concrete IR instruction obeys.
  - Bridges three major concerns: SSA value semantics (`Value`/`User`), CFG placement (`BasicBlock` list operations), and semantic annotation (metadata, flags, side effects).
  - The opcode enums and category range checks are the foundation used by `InstrTypes.h` typed wrappers.
- Risks:
  - APIs assume insertion/context invariants; several methods are explicitly undefined on unparented instructions.
  - `SubclassData` is shared low-level storage, so bitfield layout mistakes in subclasses would be subtle and ABI-sensitive.
  - Debug-info preservation is intertwined with movement APIs; using the wrong move variant risks incorrect debug record placement.
  - Many predicates are cheap range checks over opcode numbers, so correctness depends on `Instruction.def` category contiguity.
- Study notes:
  - Mentally split `Instruction` into four responsibilities: opcode taxonomy, list-node placement, metadata/debug handling, and semantic flags/queries.
  - The “generated enum from X-macro file” pattern is central: `Instruction.def` drives both numeric identity and many higher-level helpers.
  - For IR transform work, the highest-signal APIs here are movement methods, flag-copy/drop methods, and equivalence/side-effect predicates.
