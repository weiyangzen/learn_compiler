# Research: sources/llvm-project/clang/lib/CodeGen/CGDebugInfo.cpp

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/llvm-project/clang/lib/CodeGen/CGDebugInfo.cpp`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/llvm-project/clang/lib/CodeGen/CGDebugInfo.cpp/chunk-88f894ce05c3-00001-of-00002_research.md` |
| 2 | 262144-267811 | `Docs/researches/chunks/sources/llvm-project/clang/lib/CodeGen/CGDebugInfo.cpp/chunk-88f894ce05c3-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-88f894ce05c3-00001-of-00002`

## `sources/llvm-project/clang/lib/CodeGen/CGDebugInfo.cpp`

This chunk implements most of Clang CodeGen’s debug-info coordinator, centered on `CGDebugInfo`. It translates Clang AST/source constructs into LLVM debug metadata via `llvm::DIBuilder`, including compile units, files, types, functions, lexical scopes, variables, blocks, Objective-C entities, templates, namespaces/imports, vtables, call-site metadata, and retained/forward-declared metadata finalization.

Important visible symbols and mechanisms:

- `CGDebugInfo::CGDebugInfo` initializes debug emission from `CodeGenModule` options and immediately calls `CreateCompileUnit()`.
- `CreateCompileUnit()` builds the `DICompileUnit`, selecting source language, producer, emission kind, split DWARF fields, name-table kind, sysroot/SDK, checksums, embedded source, and optimization/profiling flags.
- File/source helpers include `getOrCreateFile`, `createFile`, `computeChecksum`, `getSource`, `remapDIPath`, `getLineNumber`, `getColumnNumber`, and `setLocation`.
- Type construction is split by Clang type class through `CreateTypeNode()` and many overloads of `CreateType(...)`: builtin, pointer/reference, array/vector/matrix, record, enum, typedef, function, Objective-C, block pointer, member pointer, atomic, template alias, `_BitInt`, OpenCL/HLSL/RVV/SVE/AMDGPU/WebAssembly-specific types.
- Caches and replacement maps are central: `TypeCache`, `DIFileCache`, `RegionMap`, `DeclCache`, `SPCache`, `StaticDataMemberCache`, `ReplaceMap`, `FwdDeclReplaceMap`, `ModuleCache`, `NamespaceCache`, `ObjCInterfaceCache`, and `ObjCMethodCache`.
- Scope tracking relies on `LexicalBlockStack`, `FnBeginRegionCount`, `CurLoc`, `CurInlinedAt`, and RAII helpers `ApplyDebugLocation`, `ApplyInlineDebugLocation`, and `ApplyAtomGroup`.
- Debug-key-instruction support appears through `addInstSourceAtomMetadata`, `addInstToCurrentSourceAtom`, `addInstToSpecificSourceAtom`, and function-local atom tracking in `KeyInstructionsInfo`.
- Record/class emission is handled by `CreateTypeDefinition(const RecordType *)`, `CreateLimitedType`, `getOrCreateRecordFwdDecl`, `CollectRecordFields`, `CollectCXXBases`, `CollectCXXMemberFunctions`, `CollectVTableInfo`, and related helpers.
- Function emission flows through `emitFunctionStart`, `EmitFunctionDecl`, `EmitFunctionEnd`, `EmitInlineFunctionStart`, `EmitInlineFunctionEnd`, `getOrCreateFunctionType`, `getFunctionDeclaration`, and function forward/stub creation.
- Variable emission includes `EmitDeclare`, `EmitDeclareOfAutoVariable`, `EmitDeclareOfArgVariable`, `EmitGlobalVariable`, `EmitExternalVariable`, `EmitPseudoVariable`, and block/byref-specific variants.
- Finalization happens in `finalize()`, which resolves temporary Objective-C interface declarations, forward type replacements, forward decl replacements, retained types, then calls `DBuilder.finalize()`.

Key dependencies:

- Clang AST and semantic APIs: `ASTContext`, `SourceManager`, `Decl*`, `Type*`, `RecordLayout`, `VTableBuilder`, template declarations, Objective-C declarations, attributes.
- Clang CodeGen internals: `CodeGenModule`, `CodeGenFunction`, `CGBuilderTy`, `CGBlocks`, `CGCXXABI`, `CGObjCRuntime`, `CGRecordLayout`, `ConstantEmitter`, `TargetInfo`.
- LLVM IR/debug APIs: `llvm::DIBuilder`, `DIFile`, `DICompileUnit`, `DIType`, `DISubprogram`, `DILocation`, `DIGlobalVariableExpression`, `Instruction`, `CallBase`, `Module`, `DataLayout`.
- LLVM support utilities for hashing/path handling/profiling: `MD5`, `SHA1`, `SHA256`, `sys::path`, `TimeTraceScope`.

Configuration-sensitive behavior is extensive. Visible switches include `DebugInfoKind`, `DebugTypeExtRefs`, `EmitCodeView`, `DwarfVersion`, `DebugStrictDwarf`, `DebugColumnInfo`, `DebugInfoMacroExpansionLoc`, `DebugPrefixMap`, `EmbedSource`, `DebugSrcHash`, `DebugTemplateAlias`, `DebugFwdTemplateParams`, `DebugOmitUnreferencedMethods`, `DebugStructorDeclLinkageNames`, `DebugKeyInstructions`, `DebugInfoForProfiling`, `PseudoProbeForProfiling`, `DebugNameTable`, `SplitDwarf*`, `DebuggerTuning`, and target ABI/triple properties.

Integration role:

- This file is the bridge from Clang’s AST/source model to LLVM’s debug metadata model.
- It is invoked during IR generation to attach debug locations to instructions, describe emitted functions/globals, describe local variables and parameters, and create type metadata referenced by those entities.
- It coordinates with ABI-specific layout logic for C++ vtables, bases, member pointers, Objective-C ivars/properties, block captures, CUDA/OpenCL address spaces, BPF BTF annotations, and target-specific scalable/vector types.
- It also manages incomplete/forward metadata and resolves it at finalization, which is important for recursive types and declarations emitted before definitions.

Risks and sharp edges visible in this chunk:

- Many paths depend on exact ABI/layout conventions. Examples include C++ virtual base offsets, MS inheritance model flags, Itanium constructor/destructor linkage naming, Objective-C non-fragile ivar offsets, block layout fields, and scalable vector DWARF expressions.
- Metadata caching is correctness-critical. Incorrect cache keys or premature replacement can produce stale forward declarations, duplicate metadata, or broken recursive type references.
- Location handling has subtle macro, presumed-location, column-info, and lexical-block-file behavior; changing it can affect debugger stepping and file attribution.
- Reduced debug info modes intentionally omit definitions under complex rules such as constructor homing, vtable ownership, external AST definitions, clang modules, and `dllimport`.
- The type unwrapping pipeline in `UnwrapTypeForDebugInfo()` must stay aligned with `CreateTypeNode()`; unsupported sugared/dependent types reaching codegen trigger `llvm_unreachable`.
- Template-name simplification depends on `HasReconstitutableArgs()` and can affect debugger name lookup/interoperability.
- Several comments mark known limitations/FIXMEs: bitfield separator ABI use, DWARF representation of matrix/vector masks, noexcept reconstitution, constructor homing heuristics, anonymous type names, and function declaration/definition modeling.

Study notes:

- Start with `CreateCompileUnit()`, `getOrCreateFile()`, and `EmitLocation()` to understand the source-location pipeline.
- Then follow `getOrCreateType()` → `UnwrapTypeForDebugInfo()` → `CreateTypeNode()` for type emission.
- For C++ records, trace `CreateType(const RecordType *)`, `CreateLimitedType()`, and `CreateTypeDefinition(const RecordType *)`.
- For function debug info, trace `emitFunctionStart()` and `getOrCreateFunctionType()`.
- For variables, compare `EmitDeclare()` for locals/params with `EmitGlobalVariable()` for globals.
- Treat this as a metadata orchestration file rather than normal codegen: most functions do not emit executable IR directly, but attach or construct LLVM debug metadata consumed later by LLVM backends/debuggers.

### Chunk 2: `chunk-88f894ce05c3-00002-of-00002`

## `sources/llvm-project/clang/lib/CodeGen/CGDebugInfo.cpp`

This chunk implements several debug-info helpers in Clang CodeGen: call-site debug metadata gating, constant-value debug expressions, lexical scope debug lifetime management, and UBSan-related synthetic debug locations.

Important symbols:

- `CGDebugInfo::getCallSiteRelatedAttrs()` returns `llvm::DINode::FlagAllCallsDescribed` only when optimized code, real debug info, `DebugCallSiteInfo`, and DWARF support are present. DWARF v5 is accepted directly; DWARF v4 is accepted only for LLDB/GDB tuning.
- `CGDebugInfo::createConstantValueExpression()` emits `DIExpression` constant values for integer or floating `APValue`s that fit in 64 bits. Wider constants and unsupported value kinds return `nullptr`.
- `CodeGenFunction::LexicalScope` starts and ends lexical block debug ranges using `EmitLexicalBlockStart/End`, while also managing cleanup forcing at scope exit.
- `SanitizerHandlerToCheckLabel()` and `SanitizerOrdinalToCheckLabel()` map sanitizer checks/kinds to synthetic `__ubsan_check_*` labels.
- `CodeGenFunction::SanitizerAnnotateDebugInfo()` optionally wraps the current debug location in a synthetic inline-at location for sanitizer checks configured by `SanitizeAnnotateDebugInfo`.
- `SanitizerDebugLocation` is an RAII helper that applies the sanitizer debug location and tracks `IsSanitizerScope`.

Dependencies and configuration:

- Relies heavily on `CGM.getCodeGenOpts()` for optimization level, DWARF version, debugger tuning, call-site debug emission, and sanitizer annotation policy.
- Uses LLVM debug metadata APIs: `llvm::DILocation`, `llvm::DINode::DIFlags`, `llvm::DIExpression`, and `llvm::DIFile`.
- Uses Clang semantic value types such as `clang::ValueDecl`, `APValue`, `APSInt`, and sanitizer definitions from `Sanitizers.def`.
- Sanitizer label generation depends on macro tables: `LIST_SANITIZER_CHECKS` and `SANITIZER(...)`.

Integration role:

- Bridges Clang frontend/codegen state into LLVM debug metadata.
- Ensures debug metadata is sensitive to target/debugger capabilities rather than emitted unconditionally.
- Provides RAII-based scope hooks so lexical debug blocks align with CodeGen cleanup scopes.
- Gives sanitizer-generated code distinguishable synthetic inline frames, allowing downstream tools to attribute sanitizer checks consistently.

Risks and edge cases:

- Constant debug expressions are limited to values representable in 64 bits; wider integer constants silently lose debug-value expression emission via `nullptr`.
- `SanitizerOrdinalToCheckLabel()` replaces every non-alpha character with `_`, including underscores already introduced by the prefix if processed; this is intentional per comment but worth noticing when comparing generated labels.
- The sanitizer synthetic file is hardcoded as `sanitizer/ubsan_interface.h`, used for attribution consistency rather than source fidelity.
- `SanitizerDebugLocation` asserts that sanitizer scopes are not nested; nested use would fail in assertions builds.
- DWARF v4 call-site attributes are emitted only for LLDB/GDB tuning, reflecting debugger compatibility assumptions.

Study notes:

- This code is a good example of Clang’s conservative debug-info emission: metadata is produced only when optimization/debug settings and consumer support make it useful.
- RAII objects here affect both emitted debug scopes and CodeGen cleanup behavior, so destructor ordering matters.
- Sanitizer debug annotation does not change the original source location directly; it creates a synthetic inline-at chain around the current location when configured.
