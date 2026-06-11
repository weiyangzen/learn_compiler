# Research: sources/llvm-project/clang/include/clang/AST/TypeProperties.td

Source group: `group-004776-e6b49aed1020`
Grouped report: `Docs/researches/groups/group-004776-e6b49aed1020_research.md`

## `sources/llvm-project/clang/include/clang/AST/TypeProperties.td`
Purpose: TableGen schema describing serializable/reconstructible properties of many `Type` subclasses and how to recreate them from an `ASTContext`.

Important symbols/configuration:
- Each `let Class = ... in { ... }` block declares `Property`, optional `Override`, and `Creator`.
- Properties cover semantic payload only: element/pointee types, qualifiers, template args, function ext-info, Objective-C qualifiers, HLSL attrs, etc.
- `Creator` snippets call `ASTContext` factories such as `getPointerType`, `getFunctionType`, `getTemplateSpecializationType`, `getAutoType`.

Dependencies/integration:
- Includes `PropertiesBase.td` and `TypeNodes.td`.
- Feeds TableGen-based AST serialization/reflection/codegen machinery elsewhere in Clang.
- Mirrors many classes from `Type.h`, not `TypeLoc.h`.

Risks:
- Property sets must stay consistent with type invariants and AST factory expectations; missing/extra fields can silently corrupt serialization or import/export behavior.
- Several classes use `Override` with ignored properties, which is subtle but important for canonical/cached types like `DecayedType`, `ExtVectorType`, or `ObjCInterfaceType`.

Study notes:
- This file is best read as “what data defines a type node for persistence/reconstruction”.
- Pay attention to conditionals such as canonical-vs-noncanonical tag/using types and optional/template-dependent fields.
