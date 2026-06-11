# Research: sources/llvm-project/clang/lib/AST/ItaniumMangle.cpp

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/llvm-project/clang/lib/AST/ItaniumMangle.cpp`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/llvm-project/clang/lib/AST/ItaniumMangle.cpp/chunk-f35993767de1-00001-of-00002_research.md` |
| 2 | 262144-269166 | `Docs/researches/chunks/sources/llvm-project/clang/lib/AST/ItaniumMangle.cpp/chunk-f35993767de1-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-f35993767de1-00001-of-00002`

## `sources/llvm-project/clang/lib/AST/ItaniumMangle.cpp`

**Purpose:** Implements Clang’s Itanium C++ ABI name mangling for declarations, types, expressions, templates, lambdas, thunks, ABI tags, target extension types, and several special runtime symbols. This chunk covers the main mangling context and most of `CXXNameMangler` through thunk and guard-variable mangling entry points.

**Important symbols/configuration:**
- `ItaniumMangleContextImpl`: concrete `ItaniumMangleContext`; owns discriminator state, unique internal linkage handling, synthetic `std` namespace, and public mangling entry points.
- `CXXNameMangler`: per-name mangling engine writing to `raw_ostream`; tracks substitutions, module substitutions, ABI tags, template depth, function parameter depth, ctor/dtor variant state, and integer normalization mode.
- `AbiTagState`: nested RAII state that records used/emitted `abi_tag` attributes and propagates them to parent mangling scopes.
- `FunctionTypeDepthState`: tracks nesting for mangling function parameters referenced from dependent expressions.
- ABI compatibility is controlled heavily by `LangOptions::ClangABICompat`, with many branches preserving older Clang manglings.
- Target-specific mangling appears for ARM/AArch64 NEON/SVE/SME, RISC-V RVV, OpenCL/SYCL/CUDA address spaces, pointer authentication, HLSL, WebAssembly refs, AMDGPU, PPC, Objective-C ARC/block types, and OpenMP device target type selection.

**Dependencies:**
- Clang AST declarations, types, expressions, concepts, Objective-C, OpenMP, modules, diagnostics, target info, thunks.
- LLVM utilities: `DenseMap`, `SmallVector`, `StringRef`, `APInt/APFloat` support via AST-facing APIs, `raw_ostream`, `RISCVTargetParser`.
- ABI-sensitive target hooks such as `TargetInfo::getLongDoubleMangling`, `getFloat128Mangling`, `getBFloat16Mangling`, and address-space mapping.

**Integration role:**
- Provides `mangleCXXName`, ctor/dtor comdat mangling, thunk mangling, guard variable mangling, and many helper encodings used by codegen/runtime symbol emission.
- Bridges Clang AST semantics into stable linker-visible names: effective declaration contexts, local entity discriminators, template argument encodings, closure prefixes, modules, and special substitutions like `St`, `Sa`, `Sb`, `Ss`, `Si`, `So`, `Sd`.
- Emits diagnostics rather than crashing for some unsupported manglings, especially dependent target vector forms, fixed-point literals, unsupported expression nodes, substitution failures in requires-expressions, and unnamed union NTTP cases.

**Risks / sharp edges:**
- Extremely ABI-sensitive: small encoding changes can break binary compatibility, symbol lookup, LTO, sanitizer CFI, or cross-compiler interoperability.
- Many compatibility branches depend on exact `ClangABICompat` versions; changing defaults or conditions requires tests for historical manglings.
- Substitution state is order-dependent; recursive temporary manglers must merge substitutions carefully via `extendSubstitutions`.
- Local names, lambdas, blocks, default arguments, init-captures, and anonymous entities rely on subtle discriminator and effective-context logic.
- Some FIXME paths emit placeholder strings like `_SUBSTPACK_` / `_SUBSTBUILTINPACK_`, indicating incomplete ABI coverage.
- Target-specific vector and address-space encodings are tightly coupled to backend/ABI specifications and target info.

**Study notes:**
- Start with `ItaniumMangleContextImpl::shouldMangleCXXName`, `mangleCXXName`, and `CXXNameMangler::mangle` to understand entry flow.
- Then follow `mangleNameWithAbiTags`, `mangleUnqualifiedName`, `mangleNestedName`, and `mangleLocalName` for declaration naming.
- Type mangling is centered on `mangleType(QualType)` plus overloads for every `Type` subclass.
- Template behavior is concentrated in `TemplateArgManglingInfo`, `mangleTemplateArgs`, `mangleTemplateArg`, and `mangleValueInTemplateArg`.
- Expression mangling is a large switch in `mangleExpression`; it distinguishes primary expressions from expressions wrapped as template arguments.
- This chunk ends mid-file after `mangleStaticGuardVariable`; later special-name entry points are not visible here.

### Chunk 2: `chunk-f35993767de1-00002-of-00002`

## `sources/llvm-project/clang/lib/AST/ItaniumMangle.cpp`

This chunk implements several `ItaniumMangleContextImpl` entry points that emit ABI-specific symbol names for compiler-generated C++ artifacts. The visible code is focused on special names rather than ordinary user declarations: dynamic initializer/destructor helpers, SEH helper functions, thread-local storage hooks, vtables, RTTI, reference temporaries, lambda signatures, and C++ module initializers.

Important symbols include:

- `mangleDynamicInitializer`, `mangleDynamicAtExitDestructor`, `mangleDynamicStermFinalizer`: emit internal helper names such as `__cxx_global_var_init`, `__dtor_...`, and `__finalize_...`.
- `mangleSEHFilterExpression`, `mangleSEHFinallyBlock`: produce `__filt_...` and `__fin_...` helper symbols for SEH-related generated functions.
- `mangleItaniumThreadLocalInit`, `mangleItaniumThreadLocalWrapper`: emit `_ZTH...` and `_ZTW...`, matching Itanium ABI special-name forms for TLS init/wrapper functions.
- `mangleReferenceTemporary`: emits `_ZGR...` plus a sequence ID, asserting that the mangling number is nonzero.
- `mangleCXXVTable`, `mangleCXXVTT`, `mangleCXXCtorVTable`: emit `_ZTV`, `_ZTT`, and `_ZTC` special names for virtual dispatch metadata.
- `mangleCXXRTTI`, `mangleCXXRTTIName`, `mangleCanonicalTypeName`: emit `_ZTI...` and `_ZTS...` for typeinfo structures and typeinfo names.
- `mangleLambdaSig`: delegates lambda signature mangling to `CXXNameMangler`.
- `mangleModuleInitializer`: emits `_ZGI...` for C++ module initializer functions.
- `ItaniumMangleContext::create`: factory functions constructing `ItaniumMangleContextImpl`.

Dependencies visible in the chunk include Clang AST entities such as `VarDecl`, `FunctionDecl`, `CXXRecordDecl`, `GlobalDecl`, `QualType`, `Module`, `ASTContext`, `DiagnosticsEngine`, and `LangOptions`. Output is written through `llvm::raw_ostream`. Most work is delegated to `CXXNameMangler`, which owns the lower-level encoding routines such as `mangle`, `mangleName`, `mangleType`, `mangleCXXRecordDecl`, `mangleSeqID`, `mangleLambdaSig`, and `mangleModuleNamePrefix`.

A notable configuration dependency appears in `mangleCXXCtorVTable`: substitution behavior changes based on `getLangOpts().getClangABICompat() <= LangOptions::ClangABI::Ver19`. This preserves compatibility with older Clang ABI behavior by suppressing a substitution candidate in that case.

Integration-wise, these functions are part of Clang’s ABI-facing name generation layer. Code generation can call these methods to obtain stable linker-visible or internal symbol names for runtime support structures and synthesized functions. The methods encode ABI grammar comments inline, making this file a direct bridge between Clang AST concepts and Itanium C++ ABI symbol spelling.

Risks and sharp edges:

- ABI spellings are externally observable; small changes can break binary compatibility or mismatch GCC/older Clang behavior.
- `mangleReferenceTemporary` requires `ManglingNumber > 0`; callers must enforce valid numbering before entry.
- `mangleCXXRTTI` asserts that the type has no top-level qualifiers.
- `mangleStringLiteral` is intentionally unreachable in this ABI context.
- Helper names using raw declaration names when `shouldMangleDeclName` is false must avoid collisions through linkage/context guarantees outside this chunk.

Study notes: this chunk is best read as a catalog of Itanium special-name prefixes. The repeated pattern is: construct `CXXNameMangler`, write a fixed ABI prefix, then delegate AST-specific encoding. The main exception is `__cxx_global_var_init`, where the comment says the symbol is internal and LLVM may adjust duplicates.
