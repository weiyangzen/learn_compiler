# Research: sources/llvm-project/clang/lib/Frontend/Rewrite/RewriteModernObjC.cpp

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/llvm-project/clang/lib/Frontend/Rewrite/RewriteModernObjC.cpp`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/llvm-project/clang/lib/Frontend/Rewrite/RewriteModernObjC.cpp/chunk-e8f140f70c30-00001-of-00002_research.md` |
| 2 | 262144-293270 | `Docs/researches/chunks/sources/llvm-project/clang/lib/Frontend/Rewrite/RewriteModernObjC.cpp/chunk-e8f140f70c30-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-e8f140f70c30-00001-of-00002`

## `sources/llvm-project/clang/lib/Frontend/Rewrite/RewriteModernObjC.cpp`

This chunk implements most of Clang’s “modern Objective-C” source-to-source rewriter, enabled under `CLANG_ENABLE_OBJC_REWRITER`. It defines an `ASTConsumer` named `RewriteModernObjC` that walks top-level declarations and function/method bodies, rewrites Objective-C syntax into C/C++-style runtime calls and structs, then emits rewritten source plus Objective-C metadata/image info.

Important entry points are `clang::CreateModernObjCRewriter`, `Initialize`, `HandleTopLevelDecl`, `HandleDeclInMainFile`, and `HandleTranslationUnit`. The rewriter owns a `clang::Rewriter`, AST/source context pointers, state for current function/method bodies, collected class/category implementations, synthesized interface/protocol tracking, block capture state, ivar references, and generated `Preamble` text. `ReplaceStmt`, `InsertText`, and `ReplaceText` wrap low-level edits and report macro/source rewrite warnings.

Major rewrite areas visible here include:
- Objective-C declarations: forward `@class`/`@protocol`, interfaces, categories, implementations, methods, properties, synthesized getter/setter bodies.
- Objective-C expressions/statements: message sends, `@selector`, `@encode`, string/bool/boxed/array/dictionary literals, `@try/@catch/@finally`, `@throw`, `@synchronized`, `@autoreleasepool`, fast enumeration, protocol expressions, ivar references.
- Blocks: block pointer type conversion from `^` to `*`, block literal structs/descriptors/helper functions, `__block` byref structs, copy/dispose helpers, rewritten block invocation via `__block_impl.FuncPtr`.
- ABI metadata: method/property/protocol/class/category/ivar metadata declarations and initializers, section attributes, class setup hooks, ivar offset symbols, and image info emission.

Dependencies are heavily Clang-internal: AST nodes, `ASTContext`, `DiagnosticsEngine`, `SourceManager`, `Lexer`, `Rewriter`, target triples, Objective-C AST declarations, and LLVM containers/string helpers. Runtime coupling is explicit: generated code references `objc_msgSend`, `objc_msgSendSuper`, stret/fpret variants, `objc_getClass`, `sel_registerName`, exception/synchronization/autorelease APIs, Blocks runtime helpers, `_NSConcreteGlobalBlock`, `_NSConcreteStackBlock`, and ObjC2 metadata section names.

Configuration and ABI-sensitive constants include block field/descriptor flags such as `BLOCK_FIELD_IS_OBJECT`, `BLOCK_FIELD_IS_BLOCK`, `BLOCK_FIELD_IS_BYREF`, `BLOCK_HAS_COPY_DISPOSE`, `BLOCK_IS_GLOBAL`, plus metadata flags like `CLS_META`, `CLS_ROOT`, `CLS_EXCEPTION`, and `CLS_COMPILED_BY_ARC`. `LangOpts.MicrosoftExt`, header detection, `_WIN64`, and target architecture affect emitted pragmas, imports/exports, struct layout, sections, and integer widths.

Integration role: this is a frontend rewrite consumer, not normal code generation. It delays some function body rewriting until translation-unit end so class extensions/implementations can affect ivar bitfield grouping. It emits C++-like helper code before rewritten source, rewrites declarations in the main file, and appends metadata after the rewritten buffer.

Risks and sharp edges are substantial. Many rewrites use manual character scanning (`strchr`, token offsets, source buffer walks), so macro expansions, multi-line declarations, unusual formatting, or invalid source locations can break or produce warnings. Several comments mark unsupported or partial behavior: global block literals are warned as not implemented unless tied to a global variable, `@try/@finally` with return/goto has semantic warnings, category/protocol/property multi-line handling is incomplete, and some ObjC++ cases are FIXME’d. ABI layout is hand-emitted and platform-sensitive, especially stret dispatch, ivar offsets, block byref layout, and metadata structs/sections. The code also constructs synthetic AST nodes with arena allocation and notes intentional leaks for rewritten expressions.

Study notes: follow the pipeline in this order: initialization/preamble generation, top-level declaration collection, body expression rewriting, block literal synthesis, interface/implementation rewriting, then metadata emission. For behavior bugs, inspect both the AST transformation and the textual replacement range. For ABI work, compare generated structs/sections and runtime function signatures carefully, because this file encodes runtime contracts directly in strings. The provided chunk ends mid-`Write__ivar_list_t_initializer`, so later metadata/image-info details are not visible here.

### Chunk 2: `chunk-e8f140f70c30-00002-of-00002`

## `sources/llvm-project/clang/lib/Frontend/Rewrite/RewriteModernObjC.cpp`

This chunk implements Objective-C modern ABI rewriting support by emitting C/LLVM-facing metadata strings and rewriting ivar references into explicit offset-based C expressions. It is guarded by `#endif // CLANG_ENABLE_OBJC_REWRITER`, so this is part of Clang’s optional Objective-C rewriter path.

Important symbols and behavior:

- `RewriteObjCProtocolMetaData`
  - Emits protocol metadata once per canonical protocol using `ObjCSynthesizedProtocols`.
  - Recursively emits referenced/super protocols before the current protocol.
  - Separates required/optional and instance/class methods.
  - Emits method type arrays, protocol reference lists, method lists, property lists, and root `_protocol_t` objects.
  - Uses `_OBJC_PROTOCOL_*` and `_OBJC_LABEL_PROTOCOL_$_*` symbols.

- `RewriteObjCClassMetaData`
  - Emits metadata for each implemented Objective-C class.
  - Rejects legacy implicit interfaces in modern ABI rewriting.
  - Collects named ivars, instance methods, synthesized property accessors, class methods, referenced protocols, and properties.
  - Emits ivar lists, method lists, protocol lists, property lists, `_class_ro_t`, metaclass `_class_t`, and class `_class_t`.
  - Tracks non-lazy classes through `DefinedNonLazyClasses`.

- `RewriteMetaDataIntoBuffer`
  - Top-level metadata emission driver for implemented classes and categories.
  - Emits class metadata, setup hooks, category metadata, setup hooks, class lists, category lists, and non-lazy lists.
  - Uses Mach-O Objective-C sections such as `__DATA, __objc_classlist` and `__DATA, __objc_catlist`.
  - Also supports Microsoft-style section allocation when `LangOpts.MicrosoftExt` is enabled.

- `RewriteObjCCategoryImplDecl`
  - Emits metadata for Objective-C category implementations.
  - Finds the matching category declaration from the class interface.
  - Emits category instance/class methods, property accessor methods, protocol references, properties, and category root metadata.
  - Tracks non-lazy categories.

- `RewriteObjCIvarRefExpr`
  - Rewrites Objective-C ivar references into explicit pointer arithmetic using runtime ivar offset symbols.
  - Rewrites the base expression first with replacements disabled.
  - Emits offset symbol references using either bitfield group offsets or internal ivar names.
  - Converts object pointer base to `char *`, adds the ivar offset, casts to the ivar type pointer, then dereferences.
  - Handles bitfield ivars by dereferencing a grouped record and then selecting the bitfield member.
  - Has special handling for anonymous record ivar types using `decltype(((Foo_IMPL*)0)->bar)`-style typing.

Key dependencies visible in the chunk:

- Clang AST types: `ASTContext`, `ObjCProtocolDecl`, `ObjCImplementationDecl`, `ObjCCategoryImplDecl`, `ObjCInterfaceDecl`, `ObjCIvarDecl`, `ObjCMethodDecl`, `ObjCPropertyDecl`, `Expr`, `Stmt`, `RecordDecl`, `FieldDecl`.
- Rewriter-local state: `ObjCSynthesizedProtocols`, `ObjCSynthesizedStructs`, `ClassImplementation`, `CategoryImplementation`, `DefinedNonLazyClasses`, `DefinedNonLazyCategories`, `ReferencedIvars`, `MethodInternalNames`.
- Metadata emit helpers: `WriteModernMetadataDeclarations`, `Write_method_list_t_initializer`, `Write_protocol_list_initializer`, `Write_prop_list_t_initializer`, `Write__class_ro_t_initializer`, `Write_class_t`, `Write_category_t`, `Write__ivar_list_t_initializer`.
- LLVM helpers: `llvm::utostr`, `llvm::Log2_32`, `llvm_unreachable`, `SmallVector`.

Integration role:

This code bridges Clang Objective-C AST declarations into generated C constructs that model Objective-C runtime metadata for the modern ABI. It is responsible for producing symbols and sections expected by the Objective-C runtime/linker, while also lowering source-level ivar access into plain C pointer arithmetic against generated ivar-offset globals.

Risks and sharp edges:

- Metadata is assembled by string concatenation, so naming, escaping, section spelling, and comma placement are fragile.
- Ivar alignment uses `Context->getTypeAlign(IVQT)/8` and has a visible FIXME noting host-vs-target alignment concerns.
- Several paths assume declarations exist, using `assert`, e.g. ivar lookup and implicit interface rejection.
- Protocol synthesis deduplication depends on canonical declarations; incorrect canonicalization would cause duplicate or missing metadata.
- Property accessor inclusion differs between classes and categories: class metadata checks `mustSynthesizeSetterGetterMethod`, while category metadata pushes available accessors directly.
- `RewriteObjCIvarRefExpr` constructs synthetic AST nodes manually, which is sensitive to type correctness, value categories, and source ranges.
- Anonymous record ivar handling is complex and likely ABI-sensitive.

Study notes:

- Start with `RewriteMetaDataIntoBuffer`; it shows the overall emission order.
- Then follow class/category/protocol-specific emitters to understand how Objective-C declarations become runtime metadata.
- `RewriteObjCIvarRefExpr` is separate from metadata emission: it rewrites actual expression use sites to consume the ivar-offset symbols produced elsewhere.
- Pay attention to `LangOpts.MicrosoftExt`; this chunk has parallel section-allocation behavior for Microsoft extensions alongside Mach-O-style attributes.
