# Research: sources/llvm-project/clang/utils/TableGen/ClangOpenCLBuiltinEmitter.cpp

Source group: `group-006134-d9ffc48234a8`
Grouped report: `Docs/researches/groups/group-006134-d9ffc48234a8_research.md`

## `sources/llvm-project/clang/utils/TableGen/ClangOpenCLBuiltinEmitter.cpp`
- Purpose: Generates OpenCL builtin lookup/type/signature tables plus auxiliary header and exhaustive-test outputs from `OpenCLBuiltins.td`.
- Important symbols: `BuiltinNameEmitter` owns most table emission: `EmitDeclarations`, `GetOverloads`, `GroupBySignature`, `EmitExtensionTable`, `EmitTypeTable`, `EmitSignatureTable`, `EmitBuiltinTable`, `EmitStringMatcher`, and `EmitQualTypeFinder`. `OpenCLBuiltinFileEmitterBase` expands generic types, version/extension guards, and textual signatures; derived `OpenCLBuiltinHeaderEmitter` and `OpenCLBuiltinTestEmitter` emit declarations and `.cl` test calls.
- Dependencies/configuration: Assumes records like `Builtin`, `Type`, `GenericType`, `ImageType`, `FunctionExtension`, `IntList`, and version records with `ID`. Generated semantic code depends on Clang `Sema`, `ASTContext`, `QualType`, address-space enums, and preprocessor extension macros.
- Integration role: This is the data-generation layer behind OpenCL builtin name lookup and overload construction in Sema, while also producing test/header artifacts from the same source of truth.
- Risks: `CanReuseSignature()` returns `true` on the first matching overload property set rather than proving all overloads match, so reuse logic looks too weak. `GroupBySignature()` stores raw pointer keys in `SignatureListMap` and later deletes the pointed-to vectors, leaving dangling pointer keys whose values are still used structurally. `EncodeVersions()` must stay manually synchronized with `OpenCLVersionID`. `OCL2Qual()` relies on generic types being appended after concrete types in the emitted enum.
- Study notes: The key normalization pipeline is `Builtin` records -> deduped `SignaturesList` -> grouped `SignatureListMap` -> matcher/table emission. For correctness review, focus first on signature grouping and generic-type expansion.
