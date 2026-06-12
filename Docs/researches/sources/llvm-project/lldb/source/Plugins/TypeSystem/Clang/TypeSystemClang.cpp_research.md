# Research: sources/llvm-project/lldb/source/Plugins/TypeSystem/Clang/TypeSystemClang.cpp

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_cfad440216eb_0001: lines 1-7351
- chunk_921b5b9c0775_0002: lines 7352-9774

## Synthesized Findings

### chunk_cfad440216eb_0001 lines 1-7351

# Chunk Research: chunk_cfad440216eb_0001

Source path: `sources/llvm-project/lldb/source/Plugins/TypeSystem/Clang/TypeSystemClang.cpp`
Line range: 1-7351

## Scope Summary

This chunk contains the beginning and most of the core implementation of LLDB's `TypeSystemClang`. It covers plugin registration, AST context creation, Clang target setup, direct construction of Clang declarations and types, basic type mapping from LLDB/DWARF concepts, lazy type completion, type classification, layout and child enumeration, template argument queries, and helper accessors for Clang declarations. The chunk ends in the middle of `TypeSystemClang::AddFieldToRecordType`, so field mutation is only partially visible here.

The implementation is a bridge between LLDB's `CompilerType`/`CompilerDecl` abstractions and Clang's `ASTContext`, `QualType`, and declaration graph. Most public APIs either manufacture Clang AST nodes for debug info, classify existing Clang types for LLDB data formatters/value objects, or compute child/base/field layout data for value inspection.

## APIs And Entry Points

Plugin and lifecycle APIs:

- `LLDB_PLUGIN_DEFINE(TypeSystemClang)` identifies the plugin.
- `TypeSystemClang::Initialize`, `Terminate`, and `CreateInstance` register and instantiate the type system for supported languages.
- `TypeSystemClangSupportsLanguage` accepts unknown, C, C++, Objective-C, Pascal, Rust, D, and Dylan language values.
- Constructors create either an owned `ASTContext` from a target triple or wrap an existing `ASTContext`; `Finalize` unregisters the AST from the global map and releases owned Clang support objects.

AST and target setup APIs:

- `CreateASTContext` builds `LangOptions`, identifier/builtin/selector tables, file/source/diagnostic managers, `ASTContext`, target info, builtin types, and a `ClangExternalASTSourceCallbacks` source.
- `GetASTContext(clang::ASTContext *)` uses the process-wide `ThreadSafeDenseMap` from `ASTContext *` to `TypeSystemClang *`.
- `getMangleContext`, `getTargetOptions`, and `getTargetInfo` lazily allocate Clang target/mangling state.
- `SetExternalSource` installs a Clang external AST source and marks the translation unit as externally backed.

Type construction APIs:

- Basic and builtin types: `GetBasicType`, `GetBasicTypeEnumeration`, `GetBuiltinTypeForEncodingAndBitSize`, `GetBuiltinTypeForDWARFEncodingAndBitSize`, `GetCStringType`, `GetBuiltinTypeByName`, `GetIntTypeFromBitSize`, pointer-sized integer/diff type helpers.
- Declaration-to-type conversion: `GetTypeForDecl` overloads for `NamedDecl`, `TagDecl`, `ObjCInterfaceDecl`, and `ValueDecl`.
- Record/ObjC/namespace/declaration creation: `CreateRecordType`, `CreateObjCClass`, `GetUniqueNamespaceDeclaration`, `CreateBlockDeclaration`, `CreateUsingDirectiveDeclaration`, `CreateUsingDeclaration`, `CreateVariableDeclaration`.
- Function construction: `GetDeclarationName`, `CreateFunctionDeclaration`, `CreateFunctionType`, `CreateParameterDeclaration`, `CreateBlockPointerType`, `CreateGenericFunctionPrototype`.
- Array/enum/typedef construction: `CreateArrayType`, `CreateStructForIdentifier`, `GetOrCreateStructForIdentifier`, `CreateEnumerationType`, `CreateTypedef`.
- Template construction/query support: `CreateTemplateParameterList`, `CreateFunctionTemplateDecl`, `CreateFunctionTemplateSpecializationInfo`, `CreateClassTemplateDecl`, `CreateTemplateTemplateParmDecl`, `CreateClassTemplateSpecializationDecl`, `CreateClassTemplateSpecializationType`.

Type query APIs:

- Completeness and metadata: `GetCompleteDecl`, `GetCompleteType`, `IsCompleteType`, `SetMetadataAsUserID`, `SetMetadata`, `GetMetadata`.
- Type identity/classification: `AreTypesSame`, `IsAggregateType`, `IsAnonymousType`, `IsArrayType`, `IsVectorType`, `IsRuntimeGeneratedType`, `IsCharType`, `IsConst`, `IsCStringType`, `IsFunctionType`, `IsIntegerType`, `IsEnumerationType`, `IsScopedEnumerationType`, pointer/reference checks, ObjC/C++ class checks, dynamic-type checks, scalar/typedef/void/pointer-auth checks, `GetTypeInfo`, `GetTypeClass`, `GetEncoding`, and `GetFormat`.
- Type derivation: canonical/unqualified/non-reference/pointee/pointer/reference/atomic/qualified variants, typedef underlying type, promoted integer types, formatter type stripping.
- Layout and child APIs: `GetBitSize`, `GetTypeBitAlign`, `GetNumChildren`, `GetNumFields`, `GetFieldAtIndex`, direct/virtual base counts and accessors, static field lookup, `GetDereferencedType`, `GetChildCompilerTypeAtIndex`, child-index lookup by member name or direct child name.
- Template inspection: `IsTemplateType`, `GetNumTemplateArguments`, `GetAsTemplateSpecialization`, `GetTemplateArgumentKind`, `GetTypeTemplateArgument`, `GetIntegralTemplateArgument`.
- Decl accessors: `GetAsEnumDecl`, `GetAsRecordDecl`, `GetAsTagDecl`, `GetAsTypedefDecl`, `GetAsCXXRecordDecl`, `GetAsObjCInterfaceDecl`.

## Control Flow

Initialization flows from `CreateInstance` through language and architecture validation. Apple bare-board triples with unknown OS are normalized to iOS or macOS before constructing a module or scratch type system. The constructor calls `CreateASTContext`, which initializes Clang tables and managers in dependency order, initializes builtin types if a `TargetInfo` is available, registers the AST in the global AST map, then installs an external source for lazy completion.

Most type creation methods directly allocate deserialized Clang declarations with `CreateDeserialized(ast, GlobalDeclID())`, then manually set declaration context, name, type, storage/access bits, template links, module ownership, and declaration-context membership. This direct construction path is visible for records, templates, functions, variables, parameters, enums, typedefs, blocks, and ObjC interfaces.

Type-classification flow is dominated by switches over `clang::Type::TypeClass`. Before switching, many APIs canonicalize or desugar through `RemoveWrappingTypes`, optionally preserving `Typedef` or `Atomic` sugar when the caller wants user-visible identity. These switches convert Clang types into LLDB concepts such as `TypeClass`, `Encoding`, `Format`, `TypeInfo` flags, child counts, pointee types, and minimum required language.

Lazy completion is a recurring gate before layout-sensitive operations. `GetCompleteQualType` recursively completes array elements, records, enums, ObjC object/interface types, attributed modified types, and Microsoft ABI member-pointer record classes. Record completion calls `ExternalASTSource::CompleteType`, forces `field_begin()` to load fields, and marks fields as loaded from external storage. Child enumeration, field counts, member function queries, bit size, and base access all depend on this completion path.

Child enumeration first asks `GetNumChildren` to validate bounds, then dispatches by parent type. Records enumerate direct C++ bases before fields, optionally skipping empty bases. Virtual base offsets prefer process memory/vtable inspection through `GetVBaseBitOffset` when a `ValueObject` is available, falling back to Clang static layout. ObjC objects enumerate superclass and ivars, asking `ObjCLanguageRuntime` for ivar byte offsets when a process is available. Arrays/vectors synthesize bracketed child names and compute offsets from element size. Pointers and references either transparently delegate into aggregate pointees or expose a dereferenced child.

Template construction flow distinguishes type template parameters from non-type template parameters by inspecting `TemplateArgument` kind. Existing class templates are reused only if `ClassTemplateAllowsToInstantiationArgs` says their parameter list can represent the requested instantiation values, including pack compatibility and non-type value type compatibility. Template argument inspection later handles optional pack expansion via `GetNthTemplateArgument`.

## State And Data Ownership

Important owned state in this chunk includes:

- `m_ast_up` and `m_ast_owned`, which control whether `Finalize` deletes or releases the AST.
- Clang infrastructure unique pointers for language options, diagnostics, source/file managers, identifier/selector/builtin tables, target info/options, mangle context, header search, module map, and external source.
- `m_target_triple` and cached `m_pointer_byte_size`.
- `m_decl_metadata` and `m_type_metadata`, keyed by Clang declaration/type pointer.
- The global leaked `ClangASTMap`, initialized once and intentionally not destroyed to avoid shutdown-order problems.

Module ownership is stored through Clang's owning module ID space. `SetOwningModule` and `SetMemberOwningModule` mark declarations as coming from an AST file and visible. `SetMemberOwningModule` also sets external visible/lexical storage on the parent declaration context so name/member lookup can invoke the external source.

Metadata has semantic effects beyond bookkeeping. `RecordHasFields` treats forcefully completed records as field-bearing so UI summaries can report incomplete debug info. `IsRuntimeGeneratedType` detects ObjC runtime-generated types through metadata ISA pointers. `IsPossibleDynamicType` can use `ClangASTMetadata::GetIsDynamicCXXType` when a C++ record is incomplete.

## Dependencies

This chunk depends heavily on Clang AST/Sema/Basic/Lex facilities: `ASTContext`, `QualType`, `Decl` subclasses, `RecordLayout`, `VTableContextBase`, `TargetInfo`, diagnostics, source/file managers, module maps, template declarations, printing policies, and builtin type enums.

LLDB dependencies include:

- Core and plugin infrastructure: `PluginManager`, `Debugger`, `Module`, `ObjectFile`, `SymbolFile`, `DWARFASTParserClang`, PDB/NativePDB AST parser headers.
- Expression-parser integration: `ClangASTImporter`, `ClangASTMetadata`, `ClangExternalASTSourceCallbacks`, expression/function-caller utilities.
- Runtime/value integration: `ExecutionContext`, `Process`, `Target`, `ValueObject`, `ObjCLanguageRuntime`.
- Utility types: `CompilerType`, `CompilerDecl`, `CompilerDeclContext`, `ArchSpec`, `DataExtractor`, `Flags`, `Scalar`, `ThreadSafeDenseMap`, `LLDBLog`, `Status`.

External behavior also depends on process memory. Virtual base offset recovery reads vtable/vbtable pointers from the inferior process. ObjC ivar offsets may come from `ObjCLanguageRuntime` instead of static Clang layout. Dynamic incomplete-array child counts can come from `SymbolFile::GetDynamicArrayInfoForUID` using metadata user IDs.

## Risks And Edge Cases

AST lifetime is delicate. The constructor that wraps an existing `ASTContext` stores its address in `m_ast_up` but `Finalize` must `release()` when `m_ast_owned` is false. Incorrect ownership state would either leak or delete an externally owned AST. The global AST map must also be erased before release/destruction.

Many APIs assume valid Clang AST invariants after manually creating deserialized declarations. Missing `setDeclContext`, `addDecl`, ownership-module setup, template links, access specifiers, or external-storage flags can make later Clang lookup, layout, or code generation assert or silently miss declarations.

Lazy completion can be observable and potentially expensive. Calls such as `IsCompleteType`, `GetNumChildren`, `GetBitSize`, `GetNumMemberFunctions`, and child lookup may trigger external AST source work. Some completion helpers return true for types they do not explicitly handle, which is pragmatic but can mask unsupported or dependent Clang type classes.

Type desugaring is intentionally selective and has correctness tradeoffs. `_Atomic` is treated as removable sugar in `RemoveWrappingTypes` despite the comment noting that it is not fully correct. Other call sites preserve typedefs or atomics to keep user-visible names and formatter identity stable. Changes to this helper can affect formatting, child lookup, and type classification globally.

Debug-info reconstruction is heuristic. DWARF base-type mapping falls back to size-only matching when names do not match, which can choose target-dependent integer/floating types. Rust `f128`, `_BitInt`, `__bf16`, `_Float16`, `char8_t`, and historical `__int128_t` compatibility are explicitly handled to avoid common misclassification.

Child layout has multiple ABI/runtime hazards. Virtual base offsets are static unless a live `ValueObject` and vtable context let LLDB read dynamic offsets. ObjC ivar offsets prefer runtime information because static Clang offsets may not account for runtime changes, unbacked properties, or superclass size drift. Bitfield offset calculation differs between C++ record fields and ObjC ivars and can depend on field byte size assumptions.

Several switches over Clang type and builtin kinds must stay current with upstream Clang. This chunk already contains many explicit cases for newer or specialized types such as HLSL, SVE, RVV, AMDGPU, matrix, pack indexing, and pointer authentication-related qualifiers. Missing future cases are likely to degrade to `Other`, bytes format, invalid encoding, or zero children.

Error handling is mixed. Newer layout/child APIs return `llvm::Expected` with diagnostic strings, while many older APIs return empty `CompilerType`, `false`, `0`, `UINT32_MAX`, or `nullptr`. Callers need to know which failure mode each API uses.

The chunk ends mid-function in `AddFieldToRecordType`. The visible portion validates input type systems, resolves the record AST context, prepares an identifier, and starts constructing a bit-width expression for bitfields. The actual field creation, insertion, verification, module propagation, and return behavior are in the next chunk.

## Unresolved Cross-Chunk References

- `AddFieldToRecordType` starts at line 7328 and continues beyond line 7351. Its field insertion semantics, bitfield expression construction, and interaction with later record completion are unresolved here.
- Record-definition mutation methods invoked in this chunk but not visible here include `StartTagDeclarationDefinition`, `CompleteTagDeclarationDefinition`, `SetIsPacked`, and likely base/method/ivar mutation APIs used by AST parsers.
- Helper APIs such as `GetType`, `GetQualType`, `GetCanonicalQualType`, `GetCompilerDecl`, `DeclContextGetAsDeclContext`, `GetSymbolFile`, `DumpTypeDescription`, and `GetEnumerationIntegerType(const CompilerType &)` are referenced but defined outside this chunk or in headers.
- `ScratchTypeSystemClang` construction is used by `CreateInstance` but its behavior is outside this chunk.
- The external AST source implementation (`ClangExternalASTSourceCallbacks`) controls actual lazy lookup/completion behavior and is only instantiated here.
- `TypePayloadClang` packing is partially visible through `SetOwningModule` and payload extraction, but its full bit layout and constructors/operators are outside this chunk/header context.


### chunk_921b5b9c0775_0002 lines 7352-9774

# Chunk Research: chunk_921b5b9c0775_0002

Source path: `sources/llvm-project/lldb/source/Plugins/TypeSystem/Clang/TypeSystemClang.cpp`
Line range: 7352-9774

## Scope

This chunk covers the final portion of `TypeSystemClang.cpp`. It starts inside `TypeSystemClang::AddFieldToRecordType`, immediately after bitfield-width expression construction, and continues through the end of the file. The range is mostly implementation for mutating Clang ASTs from debug information, dumping and formatting Clang types, declaration and declaration-context adapters, symbol-file-backed completion and layout hooks, scratch AST creation for expression evaluation, and force-completion metadata.

The chunk is not a standalone subsystem: many helpers it calls are defined earlier in the file or in adjacent LLDB/Clang headers. The primary local theme is "take LLDB-facing abstractions such as `CompilerType`, `CompilerDecl`, `CompilerDeclContext`, and `Target`, then manufacture or query Clang AST objects with enough metadata for expression parsing, type lookup, and debug-info reconstruction."

## APIs And Entry Points

- `AddFieldToRecordType` continuation, lines 7352-7419: finishes adding either a `clang::FieldDecl` to a C/C++ record or an `clang::ObjCIvarDecl` to an Objective-C interface. It sets decl context, name, type, bit width, owning module, public access, anonymous struct/union flags, and verifies the new decl.
- `BuildIndirectFields`, lines 7422-7527: scans anonymous struct/union fields in a record and creates `clang::IndirectFieldDecl` forwarding decls for nested fields or nested indirect fields.
- Record/member mutation helpers, lines 7529-7827: `SetIsPacked`, `AddVariableToRecordType`, integer/floating initializers for `VarDecl`, parameter declaration creation, C++ method creation, and override registration.
- C++ base and Objective-C type construction, lines 7831-8223: creates `CXXBaseSpecifier`s, transfers base classes to a `CXXRecordDecl`, sets an Objective-C superclass, creates Objective-C properties plus accessor methods, and creates Objective-C methods from symbol names.
- Completion and definition-state APIs, lines 8225-8461: toggles external storage flags, starts/completes tag or Objective-C definitions, adds enum constants, returns enum integer types, and creates C++ member pointer types.
- Dumping and value-formatting APIs, lines 8464-8928: AST dumping, symbol-file type dumping, enum value rendering including flag-style enums, scalar value dumping through `DumpDataExtractor`, type description printing, and debug-only type-name printing.
- Parser and layout APIs, lines 8930-9005: parses class template declarations, delegates tag/ObjC completion to `SymbolFile`, lazily constructs DWARF/PDB/native-PDB AST parsers, and routes record layout queries through the parser-owned `ClangASTImporter`.
- `CompilerDecl` and `CompilerDeclContext` adapters, lines 9009-9528: exposes names, mangled names, contexts, function return/argument types, constant values, name lookup, declaration nesting levels, language classification, typed downcasts, metadata access, and raw `ASTContext` access.
- `RequireCompleteType` and force-completion state, lines 9530-9553 and 9742-9768: force-completes C++/ObjC class-like types when no definition can be found and records this through `ClangASTMetadata` when metadata exists.
- `ScratchTypeSystemClang` plumbing, lines 9555-9740: defines `SpecializedScratchAST`, constructs/finalizes scratch ASTs, returns the main or isolated scratch AST for a target, dumps scratch ASTs, creates expression/function/utility helpers, forgets importer sources, and creates isolated ASTs for C++ modules.
- `LogCreation`, lines 9770-9774: expression-log message for new type-system creation.

## Control Flow

The AST construction helpers follow a common guard-heavy pattern. They validate incoming `CompilerType` or opaque type handles, recover the owning `TypeSystemClang`, convert to a specific Clang decl/type kind, create deserialized Clang declarations with `GlobalDeclID()`, populate fields manually, attach module metadata through `SetMemberOwningModule`, insert into the parent decl context, and call `VerifyDecl` where applicable.

`BuildIndirectFields` is a two-phase walk. It first scans record fields, collecting new `IndirectFieldDecl`s for anonymous struct/union members into a temporary vector, then appends those decls to the outer record after iteration. This avoids mutating the record while traversing its current field list. Nested indirect chains are copied into AST-allocated `NamedDecl **` arrays with the anonymous field prepended.

`AddMethodToCXXRecordType` dispatches by method name and type: destructor names starting with `~`, constructors whose declaration name equals the record name, overloadable operators, conversion operators, and ordinary methods. It rejects invalid function types and mismatched operator parameter counts before adding anything to the record. It also creates unnamed `ParmVarDecl`s from the function prototype because DWARF member-function parameter names are usually absent.

`AddObjCClassProperty` constructs the property decl, derives setter/getter selectors from explicit names or Objective-C defaults, applies DWARF Apple property flags and Clang property flags, looks up existing accessor methods, creates missing implicit accessor `ObjCMethodDecl`s, wires the accessor methods back to the property, and preserves metadata on the property and synthetic accessors.

`AddMethodToObjCObjectType` parses a full symbol spelling such as `-[Class selector:]` by locating the space before the selector, splitting selector pieces at `:` and `]`, counting selector components with arguments, and rejecting corrupt debug info where selector argument count and function-prototype parameter count differ. Direct Objective-C calls additionally receive `ObjCDirectAttr` and manually created implicit parameters.

`CompleteTagDeclarationDefinition` branches by tag category. C++ records get copy-constructor/copy-assignment deletion state repaired when move members are user-declared, then are completed and detached from external lexical/visible storage. Enums compute negative/positive bit requirements and best promotion type before calling `completeDefinition`.

Declaration lookup uses breadth-like expansion through `std::multimap<DeclContext *, DeclContext *>` queues. `DeclContextFindDeclByName` walks the starting context and parents until matches are found, parsing each context through `SymbolFile::ParseDeclsForContext` and optionally following `UsingDirectiveDecl`/`UsingDecl`. `CountDeclLevels` similarly walks parent scopes and using-directive imports, returning the lexical level where the target parent context, name, and optional type can be resolved.

Scratch AST control flow is target-driven. `GetForTarget` asks the target for the scratch C type system, returns the main scratch AST for `DefaultAST`, or lazily creates/returns an isolated AST for the requested `IsolatedASTKind`. Isolated ASTs share the target's persistent variable/importer infrastructure through `CreateASTSource`.

## State And Invariants

- Newly created AST declarations are mostly deserialized decls with empty source locations and `GlobalDeclID()`, reflecting debug-info reconstruction rather than parsed source.
- Member declarations are given public access by default in this range (`FieldDecl`, `VarDecl`, `CXXMethodDecl`, enum constants, indirect fields, Objective-C ivars via public access control).
- Owning module propagation is explicit for most newly inserted members. `SetMemberOwningModule` is called before insertion into the parent decl context.
- The code assumes the `CompilerType` and child/member types belong to compatible `TypeSystemClang` instances before constructing dependent Clang types, with explicit checks in several APIs.
- Objective-C property metadata is attached to the property and to any synthesized accessor decls. Accessor methods are implicit, undefined, non-variadic, and marked as property accessors.
- `SetHasExternalStorage` keeps lexical and visible external-storage bits synchronized for records, enums, and Objective-C interface declarations.
- Completing C++ records clears external storage and sets loaded-fields state. Completing enums requires a non-null integer type.
- `DumpTypeValue` refuses aggregate types and delegates typedef values to the underlying type using the underlying type width. Enums are printed symbolically only for default/enum format and only after type completion.
- Scratch ASTs keep `ClangASTSource` ownership in either `ScratchTypeSystemClang::m_scratch_ast_source_up` or `SpecializedScratchAST::m_scratch_ast_source_up`; each source installs itself and provides a proxy external source to the AST context.
- Force-completion state is split between the type-system boolean `m_has_forcefully_completed_types` and per-decl `ClangASTMetadata::IsForcefullyCompleted`.

## Dependencies

- Clang AST classes dominate this chunk: `ASTContext`, `QualType`, `RecordDecl`, `CXXRecordDecl`, `FieldDecl`, `IndirectFieldDecl`, `VarDecl`, `ParmVarDecl`, `FunctionProtoType`, `CXXMethodDecl`, `CXXConstructorDecl`, `CXXDestructorDecl`, `CXXConversionDecl`, `CXXBaseSpecifier`, `ObjCInterfaceDecl`, `ObjCIvarDecl`, `ObjCPropertyDecl`, `ObjCMethodDecl`, `EnumDecl`, `EnumConstantDecl`, `DeclContext`, `UsingDecl`, `UsingDirectiveDecl`, and related attributes/selectors.
- LLDB abstraction dependencies include `CompilerType`, `CompilerDecl`, `CompilerDeclContext`, `CompilerContext`, `ConstString`, `Scalar`, `Declaration`, `Stream`, `StreamFile`, `DataExtractor`, `ExecutionContextScope`, `Target`, `Process`, `Address`, `ValueList`, `ValueObject`, and expression helper classes.
- Symbol/debug-info dependencies include `SymbolFile`, `TypeList`, `TypeSP`, `DWARFASTParserClang`, `PDBASTParser`, `npdb::PdbAstBuilderClang`, `ClangASTImporter`, `ClangASTSource`, `ClangASTMetadata`, and `ClangPersistentVariables`.
- Earlier-file helpers are required for full behavior: `VerifyDecl`, `SetMemberOwningModule`, `addOverridesForMethod`, `IsOperator`, `CheckOverloadedOperatorKindParameterCount`, `ConvertAccessTypeToAccessSpecifier`, `CreateParameterDeclaration`, `GetTypeNameForDecl`, `Extract`/mangling support through `getMangleContext`, `CreateDeclContext`, `GetCompilerDecl`, `GetTypeForDecl`, `AreTypesSame`, `RemoveWrappingTypes`, and `ClangUtil` conversion helpers.
- External formatting and diagnostics helpers include `clang::CreateASTDumper`, `DumpDataExtractor`, `FunctionCallLabel::fromString`, `Mangled::IsMangledName`, `LLDB_LOG_ERROR`, `LLDB_LOG`, and `GetLog`.

## Risks

- The range starts mid-function. Lines 7352-7358 only make sense with the preceding chunk's validation and bitfield setup for `AddFieldToRecordType`.
- `AddMethodToCXXRecordType` returns immediately when `is_artificial` is true at lines 7683-7684, making the later block at lines 7794-7815 that handles artificial trivial constructors/destructors/assignment operators unreachable in the current visible code path. This may be intentional after a policy change, but the stale block is a maintenance hazard.
- `BuildIndirectFields` line 7519 calls `record_decl->hasFlexibleArrayMember()` when the comment says to tell the record decl about a flexible array member. If this is only a query in the Clang API, it has no visible setter effect; the merged report should verify the Clang API contract.
- Objective-C property setter lookup occurs before checking `setter_sel.isNull()` at lines 8037-8040. If readonly properties leave `setter_sel` null, this relies on Clang lookup tolerating a null selector or on selector defaults elsewhere.
- `AddObjCClassProperty` creates `property_setter_no_colon` with `strlen(property_setter_name) - 1`, assuming the supplied setter name is non-empty and colon-terminated.
- Several creation functions check newly allocated decl pointers after dereferencing them. For Clang factory methods this is normally safe, but the null checks are not protective against allocation/factory failure before use.
- `DeclContextFindDeclByName` and `CountDeclLevels` can trigger symbol-file parsing while walking decl contexts. The search queue plus `searched` set prevents simple cycles, but behavior depends on `ParseDeclsForContext` not invalidating assumptions in surprising ways.
- `CountDeclLevels` explicitly skips translation-unit using directives because DWARF has a shared top-level translation unit. This avoids false positives but may miss legitimate top-level using imports; the comment marks this as unfinished.
- `RequireCompleteType` calls `StartTagDeclarationDefinition` for C++ and Objective-C class-like types, then later asks `ClangUtil::GetAsTagDecl(type)` for metadata. For Objective-C object/interface types this may not produce a tag decl, so force-completion metadata may not be recorded for all paths.
- `SetDeclIsForcefullyCompleted` only marks a decl if metadata already exists. Force-completed decls without prior metadata return false and leave `m_has_forcefully_completed_types` unchanged.
- `CreateASTSource` dereferences `m_target_wp.lock()` without checking for expiration. Constructors and normal scratch-AST lifetime likely guarantee a live target, but the local function has no defensive null path.
- Dumping and debug helpers use `printf`/stdout and Clang dump APIs directly; these are diagnostic-facing and not structured output APIs.

## Unresolved Cross-Chunk References

- The beginning of `AddFieldToRecordType`, including its signature, argument validation, identifier setup, and bitfield preconditions, is before line 7352.
- Definitions for `VerifyDecl`, `SetMemberOwningModule`, `addOverridesForMethod`, operator parsing, access conversion, Clang type wrapping/unwrapping, and metadata storage are earlier in `TypeSystemClang.cpp`.
- Type declarations and virtual-interface contracts for the methods implemented here are in `TypeSystemClang.h`, outside this chunk.
- The concrete behavior of `ClangASTMetadata`, especially force-completion and object-pointer language flags, is defined outside this chunk.
- Parser implementations for DWARF, PDB, and native PDB completion/layout are outside this file; this chunk only lazily constructs and delegates to them.
- `SymbolFile::ParseDeclsForContext`, `SymbolFile::CompleteType`, and `SymbolFile::GetTypes` are external contracts that determine how much AST content is available during lookup, dump, completion, and layout.
- `ScratchTypeSystemClang::IsolatedASTKind` currently only handles `CppModules` in the visible switches; any future enum values must be added to both naming helpers in this chunk.

