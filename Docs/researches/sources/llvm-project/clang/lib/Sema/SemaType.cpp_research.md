# Research: sources/llvm-project/clang/lib/Sema/SemaType.cpp

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/llvm-project/clang/lib/Sema/SemaType.cpp`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/llvm-project/clang/lib/Sema/SemaType.cpp/chunk-60812205e151-00001-of-00002_research.md` |
| 2 | 262144-400799 | `Docs/researches/chunks/sources/llvm-project/clang/lib/Sema/SemaType.cpp/chunk-60812205e151-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-60812205e151-00001-of-00002`

## `sources/llvm-project/clang/lib/Sema/SemaType.cpp`

Partial view of Clang’s type semantic analysis implementation. This chunk covers the front half of converting parser declarators and declaration specifiers into `QualType` plus `TypeSourceInfo`, including validation, attribute redistribution, diagnostics, nullability inference, ARC ownership inference, function/array/pointer construction, and `TypeLoc` population.

Purpose:
- Implements core `Sema` routines for building C/C++/ObjC/OpenCL/HLSL/etc. types from parsed declarators.
- Central entry points visible here are `Sema::GetTypeForDeclarator`, `Sema::GetTypeForDeclaratorCast`, `Sema::ActOnTypeName`, and builder helpers such as `BuildQualifiedType`, `BuildPointerType`, `BuildReferenceType`, `BuildArrayType`, `BuildFunctionType`, `BuildVectorType`, `BuildMatrixType`, and `BuildAddressSpaceAttr`.

Important symbols and configuration:
- `TypeProcessingState` tracks per-declarator state: current chunk index, saved decl-spec attributes, ignored type attributes, `AttributedType` to `Attr` mappings, macro-qualified type locations, `noderef`, and HLSL parameter modifier state.
- Attribute category macros define dispatch groups: `OBJC_POINTER_TYPE_ATTRS_CASELIST`, `CALLING_CONV_ATTRS_CASELIST`, `FUNCTION_TYPE_ATTRS_CASELIST`, `MS_TYPE_ATTRS_CASELIST`, `NULLABILITY_TYPE_ATTRS_CASELIST`.
- `ConvertDeclSpecToType` maps `DeclSpec::TST_*` specifiers into AST types and emits language/target diagnostics for `_BitInt`, `__int128`, `_Float16`, `__bf16`, `__float128`, `__ibm128`, OpenCL image/sampler/double feature gates, fixed point, complex/imaginary, `auto`, constrained auto, `_Atomic`, HLSL intangible types, etc.
- `GetFullTypeForDeclarator` walks declarator chunks from inside out, building parens, pointers, references, arrays, functions, member pointers, block pointers, and pipes.
- `GetTypeSourceInfoForDeclarator` reconstructs source-location information using `TypeSpecLocFiller` and `DeclaratorLocFiller`.

Dependencies:
- Heavy integration with Clang AST/Sema infrastructure: `ASTContext`, `QualType`, `TypeLoc`, `DeclSpec`, `Declarator`, `ParsedAttr`, `FunctionProtoType::ExtProtoInfo`, diagnostics, target info, CUDA/OpenCL/HLSL/ObjC semantic helpers.
- Uses LLVM utilities such as `SmallVector`, `DenseMap`, `ArrayRef`, sorting helpers, `APSInt`, and `llvm_unreachable`.
- Pulls generated type lists from `.def` files: `TransformTypeTraits.def`, `OpenCLImageTypes.def`, `HLSLIntangibleTypes.def`.

Integration role:
- This is a semantic choke point between parsing and AST construction. Parser-produced `DeclSpec`/`DeclaratorChunk` structures become validated Clang types with diagnostics and source locations.
- Attribute processing is distributed across decl-specs, declarator chunks, and declaration-name positions before final type construction.
- Language modes and target constraints are enforced here for ABI-relevant constructs: calling conventions, Swift parameter ABI, OpenCL address spaces, WebAssembly reference/table restrictions, CUDA/HIP kernel calling convention, half-return support, vector/matrix layout constraints, and function prototype rules.
- ObjC ARC and nullability are deeply integrated: implicit lifetimes, writeback inference, `assume_nonnull`, NSError/CFError pointer special cases, and delayed diagnostics.

Risks:
- Attribute movement is order-sensitive. `TypeProcessingState::AttrsForTypes` explicitly compensates for the two-phase type/typeloc construction, and bugs here can misattach source attributes.
- `GetFullTypeForDeclarator` has many recovery paths that replace invalid types with `int`; later `TypeLoc` filling depends on `AreDeclaratorChunksValid`.
- Nullability inference depends on declarator shape classification, file-level state, and context. Small changes can alter diagnostics or inferred ABI-visible annotations.
- Function type construction combines many concerns: trailing returns, explicit object parameters, OpenCL restrictions, exception specs, calling conventions, ext parameter ABI, K&R promotion, and C/C++ standard-version behavior.
- Address-space handling distinguishes value-dependent and non-dependent cases; incorrect wrapping can create duplicate address spaces or lose dependent source info.

Study notes:
- Start with the pipeline: `GetTypeForDeclarator` → `GetDeclSpecTypeForDeclarator` → `ConvertDeclSpecToType` → `GetFullTypeForDeclarator` → `GetTypeSourceInfoForDeclarator`.
- Declarator chunks are processed in reverse semantic order in `GetFullTypeForDeclarator`; source-location filling later walks corresponding `TypeLoc`s.
- Attribute behavior is split into redistribution helpers, direct type builders, and final ignored-attribute diagnostics.
- For ABI-sensitive behavior, focus on `getCCForDeclaratorChunk`, `checkExtParameterInfos`, `BuildFunctionType`, and the function-chunk handling inside `GetFullTypeForDeclarator`.
- The chunk ends mid-`HandleAddressSpaceTypeAttribute`, so later type-attribute handlers and `processTypeAttrs` dispatch are not visible here.

### Chunk 2: `chunk-60812205e151-00002-of-00002`

## `sources/llvm-project/clang/lib/Sema/SemaType.cpp`

This chunk implements a large part of Clang Sema’s type attribute processing and type-completeness/type-transform helpers. It sits at the boundary between parsed declarator attributes and canonical/sema-checked `QualType` construction.

Important symbols include `processTypeAttrs`, which dispatches parsed attributes by `ParsedAttr::Kind`, applies them to `QualType`, marks attributes as type-used, moves misplaced attributes to declarator chunks, and emits diagnostics. Attribute handlers cover Objective-C ownership/GC/kindof/nullability, calling conventions, ARM SME/SVE/MVE, RISC-V RVV, WebAssembly funcref, MS pointer qualifiers, pointer authentication, OpenCL access, HLSL resource/parameter modifiers, vector/matrix types, overflow behavior types, lifetime annotations, `annotate_type`, and function effects such as `nonblocking`/`nonallocating`.

`FunctionTypeUnwrapper` is a key local utility. It unwraps arrays, pointers, references, attributed types, parens, macro-qualified types, and desugared layers to find an underlying `FunctionType`, then rebuilds the original wrapper structure after modifying function `ExtInfo` or `ExtProtoInfo`. This is central for attributes that semantically apply to a function type even when syntactically attached through pointers, arrays, or typedef sugar.

The chunk depends heavily on Clang AST/Sema infrastructure: `Sema`, `ASTContext`, `QualType`, `ParsedAttr`, `Declarator`, `DeclaratorChunk`, `FunctionProtoType::ExtProtoInfo`, diagnostics in `diag::*`, target information, language options, Objective-C helpers, HLSL helpers, template instantiation machinery, and module visibility/reachability checks. It also uses LLVM utilities such as `APSInt`, `APInt`, `SmallVector`, `StringRef`, `Triple`, and optional-like APIs.

Integration role: this code normalizes source-level type annotations into AST types while preserving source spelling through `AttributedType` where needed. It also enforces target/language feature gates: ARC and Objective-C weak support, `-fexperimental-overflow-behavior-types`, SVE/RVV vector-bit modes, CMSE, CF protection, pointer authentication, matrix types, HLSL versions, OpenCL image/pipe rules, and ABI-specific calling conventions.

Risk areas are high because small changes affect diagnostics, ABI type identity, template instantiation, and source preservation. Specific risks include attribute ordering interactions in `processTypeAttrs`, incorrect redistributing of attributes from decl-specifiers to declarator chunks, losing sugar/source info in `FunctionTypeUnwrapper`, conflicting calling convention or function-effect handling, nullability conflicts across typedefs, and target-specific vector or pointer address-space assumptions.

The later part handles complete-type requirements and builtin type transforms. `completeExprArrayBound`, `getCompletedType`, and `RequireCompleteTypeImpl` instantiate template definitions when incomplete array bounds or class template specializations are needed. Module visibility is checked through `hasAcceptableDefinition`, `hasVisibleDefinition`, and `hasReachableDefinition`. Microsoft pointer-to-member ABI behavior is locked through `assignInheritanceModel`.

Type transform helpers implement semantic forms for compiler builtins: enum underlying type, add/remove pointer/reference, decay, remove extents, remove cv/ref/restrict, signedness changes, pack indexing types, `typeof`, `decltype`, count-attributed array/pointer types, and `_Atomic`. These functions are conservative about dependent types and diagnose invalid complete-type, enum, atomic, bit-int, boolean, and signedness cases.

Study notes: start with `processTypeAttrs`, then trace individual handlers by attribute family. For ABI-sensitive behavior, focus on `handleFunctionTypeAttr`, `getCCTypeAttr`, `adjustMemberFunctionCC`, MS pointer qualifiers, pointer authentication, and target vector attributes. For type-system correctness, study nullability rebuilding/distribution, Objective-C lifetime handling, `FunctionTypeUnwrapper::wrap`, and `RequireCompleteTypeImpl`.
