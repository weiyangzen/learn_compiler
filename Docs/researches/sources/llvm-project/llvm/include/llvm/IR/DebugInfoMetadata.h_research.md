# Research: sources/llvm-project/llvm/include/llvm/IR/DebugInfoMetadata.h

Source group: `group-006200-1aa132d5d6f9`
Grouped report: `Docs/researches/groups/group-006200-1aa132d5d6f9_research.md`

## `sources/llvm-project/llvm/include/llvm/IR/DebugInfoMetadata.h`
Purpose: this is the central declaration header for LLVM IR debug metadata nodes. It defines the class hierarchy rooted in `DINode`/`MDNode`, factory macros for `get`/`getDistinct`/`getTemporary`, and the typed metadata APIs used to model source files, scopes, types, variables, expressions, locations, macros, and compile units.

Important symbols/configuration:
- `DEFINE_MDNODE_GET*` macros standardize uniqued/distinct/temporary construction across metadata classes.
- `DISourceLanguageName` carries either plain language IDs or versioned language IDs.
- `DINode::DIFlags` and `DISubprogram::DISPFlags` encode many ABI/debug semantics into bitfields sourced from `DebugInfoFlags.def`.
- `EnableFSDiscriminator` and the `DILocation` discriminator helpers govern line-discriminator encoding, including interaction with pseudo probes.
- Major node families visible here:
  - structural/base: `DINode`, `GenericDINode`, `DIScope`, `DIType`, `DIVariable`, `DIExpression`
  - type system: `DIBasicType`, `DIFixedPointType`, `DIStringType`, `DIDerivedType`, `DISubrangeType`, `DICompositeType`, `DISubroutineType`
  - scope/program: `DIFile`, `DICompileUnit`, `DILocalScope`, `DISubprogram`, `DILexicalBlock`, `DILexicalBlockFile`, `DINamespace`, `DIModule`
  - source entities: `DILocalVariable`, `DIGlobalVariable`, `DILabel`, `DIObjCProperty`, `DIImportedEntity`
  - debug-value helpers: `DIAssignID`, `DIArgList`, `DebugVariable`, `DebugVariableAggregate`
- Many classes pack state into `SubclassData1/16/32` and fixed operand slots; `N_OPERANDS` / `MY_FIRST_OPERAND` constants document those layouts.

Dependencies:
- Core IR metadata/value types: `Metadata.h`, `Constants.h`, `ConstantAsMetadata`, `MDString`, `MDTuple`, `ValueAsMetadata`.
- Debug-specific helpers: `DbgVariableFragmentInfo.h`, `PseudoProbe.h`, `Discriminator.h`.
- LLVM ADTs heavily shape the API: `ArrayRef`, `PointerUnion`, `SmallVector`, `iterator_range`, `DenseMapInfo`, `optional`.

Integration role:
- This header is the typed API layer between frontends/transforms and downstream debug consumers such as the verifier, bitcode reader/writer, DWARF emission, pseudo-probe profiling, and variable-location tracking.
- The newer assignment/value tracking path is already reflected via `DIAssignID`, `DIArgList`, and `DebugVariable`, so this file bridges classic metadata nodes with newer debug-record machinery.

Risks:
- Operand indexing is manual and pervasive; changing layout is high-risk because accessors assume exact operand numbers.
- Mutation is only valid for `distinct` nodes in specific cases; misuse can break uniquing or trigger RAUW behavior.
- `DILocation` discriminator logic is subtle: FS discriminators, pseudo-probe discriminators, duplication factors, and copy identifiers all share one encoded field.
- `DIExpression` is effectively a bytecode container; invalid operator sequences or incorrect variadic/non-variadic handling will surface late.
- ODR uniquing for `DICompositeType` and retained-node cleanup in `DISubprogram` show that cross-module merging is a known sharp edge.

Study notes:
- Read this header by hierarchy, not linearly: `DINode` -> scopes/types/variables -> `DILocation`/`DIExpression`.
- Pay attention to which classes are uniqued versus intentionally distinct-only (`DIAssignID`, `DICompileUnit`).
- For transforms, the most operationally important pieces are `DISubprogram`, `DILocation`, `DILocalVariable`, `DIExpression`, and fragment/discriminator helpers.
