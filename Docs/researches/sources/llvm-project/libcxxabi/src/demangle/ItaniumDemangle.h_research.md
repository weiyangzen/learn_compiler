# Research: sources/llvm-project/libcxxabi/src/demangle/ItaniumDemangle.h

## Purpose
`ItaniumDemangle.h` is the core, header-only Itanium C++ ABI demangler used by libc++abi and mirrored into LLVM's generic demangle library. It parses mangled names and types into a small AST of `Node` subclasses, then emits a demangled spelling through `OutputBuffer`. It covers ordinary names, local/nested names, operator encodings, built-in and compound types, templates, substitutions, expressions, lambdas, constraints/requires expressions, special ABI names such as vtables and thunks, and vendor or language-extension encodings.

The file is intentionally self-contained and avoids depending on libc++ runtime facilities beyond basic C/C++ headers and local demangle utilities, because it is shared between projects and used in low-level runtime contexts.

## Important APIs/Data Structures
`PODSmallVector<T, N>` is a minimal vector for trivially copyable/default-constructible objects with inline storage, `malloc`/`realloc` growth, move support, and no dependency on standard containers. The parser uses it for the temporary name stack, substitution table, template parameter lists, and forward template references.

`Node` is the abstract AST base. It defines the `Kind` enum from `ItaniumNodes.def`, precedence metadata for expression printing, and caches for RHS components, arrays, and function types. The key print API is `print(OutputBuffer&)`, which dispatches to `printLeft` and sometimes `printRight` to represent C++ declarator syntax.

`NodeArray` stores a contiguous array of `Node*` allocated by the parser allocator. It provides comma-separated printing and string-literal reconstruction for arrays of integer literals.

The numerous `Node` subclasses model demangled syntax: type nodes such as `QualType`, `PointerType`, `ReferenceType`, `ArrayType`, `FunctionType`, and `PointerToMemberType`; name nodes such as `NestedName`, `LocalName`, `ModuleName`, `NameWithTemplateArgs`, and `SpecialSubstitution`; template nodes such as `TemplateArgs`, `ParameterPack`, `TemplateArgumentPack`, `ParameterPackExpansion`, `ForwardTemplateReference`, and template parameter declaration nodes; expression nodes such as `BinaryExpr`, `CallExpr`, `NewExpr`, `FoldExpr`, `RequiresExpr`, and literal nodes.

`AbstractManglingParser<Derived, Alloc>` is the main CRTP parser. It expects `Alloc` to provide `makeNode<T>()`, `allocateNodeArray()`, and `reset()`. Its public top-level entry is `parse(bool ParseParams = true)`, and `ManglingParser<Alloc>` is the concrete CRTP wrapper.

`OperatorInfo Ops[]` is the sorted operator encoding table. `parseOperatorEncoding()` performs a manual binary search to avoid linking standard library algorithms.

## Control Flow
Demangling starts in `AbstractManglingParser::parse`. It recognizes `_Z`/`__Z` Itanium encodings, Apple block-invoke extensions beginning with `___Z`/`____Z`, allocation-token extensions, or falls back to parsing a type. The top-level routine rejects trailing unconsumed characters unless a known suffix extension is captured as `DotSuffix`.

`parseEncoding` parses special names first for `G` and `T` prefixes, otherwise parses a `<name>`, resolves forward template references, optionally parses `enable_if` attributes, return types for template/conversion contexts, parameter types, explicit object parameters, cv/ref qualifiers tracked in `NameState`, and trailing requires clauses. It returns either a plain name/data node or a `FunctionEncoding`.

Name parsing is divided into `parseName`, `parseLocalName`, `parseUnscopedName`, `parseNestedName`, `parseUnqualifiedName`, constructor/destructor parsing, source-name parsing, module-name parsing, and unresolved-name parsing. These routines maintain `Names` for temporary node accumulation and `Subs` for ABI compression substitutions.

Type parsing is a large switch in `parseType`. It handles builtin scalar encodings, extended `D*` forms such as decimal floats, `char8_t`, `_BitInt`, binary floating point, constrained auto, decltype, vector types, pack indexing, function/array/pointer/member/reference types, class-enum names, template parameters, template-template arguments, and substitutions. Non-builtin parsed types are pushed into `Subs` as substitution candidates.

Expression parsing starts in `parseExpr` by consuming optional global scope, checking the operator table, then building expression-specific nodes according to operator kind. It also handles primary literals, fold expressions, braced init lists, `noexcept`, requires expressions, parameter-pack operations, subobject expressions, throw expressions, vendor calls, and unresolved names.

Template parsing is mediated by `TemplateParams`, `OuterTemplateParams`, `ScopedTemplateParamList`, and `SaveTemplateParams`. `parseTemplateArgs` can tag arguments into the template parameter table, converts argument packs to `ParameterPack`, and records requires clauses. `ForwardTemplateReference` supports conversion-function template cases where a template argument is encountered after the type that references it.

Printing is AST-driven. Every node implements `printLeft`, optionally `printRight`, and often `match` for structural visiting. `Node::visit` uses the `ItaniumNodes.def` list to cast to the concrete type. Complex declarators rely on RHS caches and the left/right split to parenthesize arrays, function pointers, references, and pointer-to-member types correctly.

## Dependencies
The header includes local `DemangleConfig.h`, `StringViewExtras.h`, and `Utility.h`. It depends on `ItaniumNodes.def` for the `Node::Kind` enum and `Node::visit` switch.

Standard dependencies are deliberately small: algorithms, C character/string/memory headers, integer limits, placement new, `std::string_view`, type traits, and utility support. Memory for parser-owned nodes is delegated to the template allocator rather than hard-coded here.

`OutputBuffer` is defined in `Utility.h` and is the sink used by all AST printing. `starts_with` from `StringViewExtras.h` is used in parsing and special substitution handling.

## Integration Points
libc++abi uses this demangler under `__cxa_demangle` through surrounding implementation code outside this file. LLVM keeps a copied version in `llvm/include/llvm/Demangle`, updated by `cp-to-llvm.sh`; comments in this file and README identify libc++abi's copy as canonical.

External consumers integrate by instantiating `ManglingParser<Alloc>` or a derived parser and providing an allocator with the expected allocation API. `OutputBuffer` can be subclassed to observe printing via virtual `printLeft`, `printRight`, `notifyInsertion`, and `notifyDeletion`.

The node list in `ItaniumNodes.def` is a compile-time contract. Adding a node class requires updating the def file so `Kind`, `visit`, and node-kind traits stay synchronized.

## Risks
Parser state is highly coupled: `First`, `Last`, `Names`, `Subs`, `TemplateParams`, `OuterTemplateParams`, forward refs, and feature flags must be restored correctly on recursive grammar boundaries. Small state leaks can produce wrong substitutions or malformed template output.

The file parses untrusted mangled strings recursively and allocates nodes while doing so. It has several cycle guards for reference collapsing and forward references, but new node forms need the same care to avoid infinite recursion, stack growth, or invalid `Ref` dereferences.

Operator parsing depends on `Ops[]` staying sorted by encoding. A new unsorted operator entry would make binary search fail.

Output formatting depends on precedence, RHS-component caches, and `OutputBuffer` insertion/deletion notifications. Incorrect cache values can mis-parenthesize function pointers, arrays, references, parameter packs, or template expressions.

Floating literal demangling depends on target long-double layout macros, byte order, and fixed hex widths. Unsupported `__LDBL_MANT_DIG__` configurations trigger a preprocessor error.

Because this is a copied cross-project file, local-only edits can diverge from LLVM unless propagated through the documented copy script.

## Test/Build Signals
The file is included as a header and must compile in both libc++abi and LLVM demangle contexts. The README points to libc++abi demangle tests and LLVM Demangle unit tests as the normal validation surface.

Relevant behavioral tests should cover `_Z` encodings, type-only parsing, special names, substitutions, operator names/expressions, lambdas, concepts/requires clauses, modules, parameter packs, pack indexing, `_BitInt`, floating literals, Objective-C protocol rewriting, and Apple block-invoke/allocation-token extensions.

Fuzzing is explicitly recommended by the directory README for non-trivial demangler changes, using the libc++abi demangle fuzzer. Build failures around this header often indicate node-list drift, allocator API mismatch, missing local demangle utilities, or unsupported target float layout.
