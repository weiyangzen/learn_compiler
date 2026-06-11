# Research: sources/llvm-project/clang/utils/TableGen/ClangASTPropertiesEmitter.cpp

Source group: `group-006132-abd5d79d45ac`
Grouped report: `Docs/researches/groups/group-006132-abd5d79d45ac_research.md`

## `sources/llvm-project/clang/utils/TableGen/ClangASTPropertiesEmitter.cpp`
Purpose: emits reader/writer support code for serialized AST properties, including node-specific dispatch, property traversal, and basic property-type adapters.
Important symbols: `ReaderWriterInfo`, `NodeInfo`, `CasedTypeInfo`, `ASTPropsEmitter`, `Validator`, `emitNodeReaderWriterClass`, `emitReadOfProperty`, `emitWriteOfProperty`, and `emitBasicReaderWriterFile`.
Dependencies/integration: consumes the schema defined in `ASTTableGen.h` and generates CRTP-style AST property readers/writers plus `BasicReader`/`BasicWriter` helpers for Clang serialization infrastructure.
Risks/study notes: validation is front-loaded and fatal on duplicate properties, missing creators, or bad optional packing rules; this file is the semantic bridge between declarative `.td` property descriptions and concrete serialization code, so changes here can affect AST persistence behavior widely.
