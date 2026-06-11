# Research: sources/llvm-project/clang/include/clang/Basic/Attr.td

Source group: `group-004781-b5b386bcd46d`
Grouped report: `Docs/researches/groups/group-004781-b5b386bcd46d_research.md`

## `sources/llvm-project/clang/include/clang/Basic/Attr.td`

`Attr.td` is Clang’s central TableGen schema for attributes. It defines the meta-model for attributes themselves, then instantiates a very large catalog of concrete attributes spanning GNU/C++11/C23/declspec/pragma/HLSL/OpenMP/OpenCL/CUDA/ObjC/target-specific spellings. This file is not implementation logic in the usual sense; it is declarative compiler infrastructure that drives generated parsing, AST nodes, Sema hooks, serialization hooks, documentation grouping, and pragma support.

Important framework symbols:
- `DocumentationCategory`, `Documentation`, `DocDeprecated`, `InternalOnly`, `Undocumented`: documentation metadata and suppression rules.
- `AttrSubject`, `SubsetSubject`, `SubjectList`, `AttrSubjectMatcherRule`, `AttrSubjectMatcherSubRule`: define what declarations/statements/types an attribute may appertain to, including `#pragma clang attribute` matcher vocabulary.
- `Argument` and subclasses such as `IntArgument`, `ExprArgument`, `DeclArgument`, `EnumArgument`, `WrappedAttr`, `ParamIdxArgument`: the schema for parsed/stored attribute arguments, including fake/serialized-only fields.
- `Spelling` and subclasses `GNU`, `Clang`, `CXX11`, `C23`, `Declspec`, `Keyword`, `Pragma`, `HLSLAnnotation`: source-level spellings and versioning.
- `LangOpt` and `TargetSpec` hierarchies: gating by language mode or target triple/ABI/object format.
- `LateAttrParseKind`: opt-in for immediate vs standard vs experimental late parsing.
- `Attr` and subclasses such as `TypeAttr`, `StmtAttr`, `InheritableAttr`, `DeclOrTypeAttr`, `IgnoredAttr`, `TargetSpecificAttr`: core generation contract for each attribute.
- `MutualExclusions`: declarative incompatibility groups.

Dependencies visible in the file:
- Includes `AttrDocs.td`, `DeclNodes.td`, and `StmtNodes.td`, so subject definitions depend on Clang’s decl/stmt taxonomies and separate documentation fragments.
- Embedded predicates and helpers reference Clang/LLVM types like `ParmVarDecl`, `FunctionDecl`, `ObjCMethodDecl`, `FunctionProtoType`, `StorageClass`, `llvm::Triple`, `TargetInfo`, `AttributeCommonInfo`, `ASTContext`, `ASTRecordWriter`, and `ASTRecordReader`.
- Many `AdditionalMembers` blocks assume generated C++ attribute classes exist and can embed helper methods, cached state, or serialization-only fields.

Integration role:
- Concrete `def`s such as `Aligned`, `AlwaysInline`, `Availability`, `DeviceKernel`, `NoSanitize`, `Target`, `OMPDeclareVariant`, `RootSignature`, etc. are the canonical source of truth for attribute spellings, subjects, args, inheritance, parsing mode, and language/target availability.
- Flags like `ASTNode`, `SemaHandler`, `SimpleHandler`, `HasCustomParsing`, `HasCustomSerialization`, `ParseArgumentsAsUnevaluated`, `ParseArgsInFunctionScope`, `StrictEnumParameters`, and `PragmaAttributeSupport` control how generated code and handwritten compiler logic connect.
- `AdditionalMembers` is a major extension point: many attributes inject helper APIs directly into generated classes, e.g. platform canonicalization in `Availability`, feature parsing in `Target`/`TargetClones`, or HLSL binding helpers.

Notable patterns in the visible catalog:
- Heavy reuse of subject subsets (`LocalVar`, `FunctionLike`, `HasFunctionProto`, `HLSLEntry`, `ExternalGlobalVar`) to centralize semantic applicability.
- Target sharing via `TargetSpecificAttr` plus optional shared `ParseKind` for same-spelled but target-distinct attributes like `interrupt`.
- Internal-only attrs with no spellings are used as compiler markers or pragma materialization artifacts.
- Some attrs intentionally suppress AST nodes (`ASTNode = 0`) because semantics are represented elsewhere, e.g. vector-like type attrs.
- Some attrs opt into fake arguments to preserve semantic state without changing user syntax, especially for serialization or post-parse bookkeeping.

Risks and maintenance traps:
- This is schema-level infrastructure: changing spellings, argument order/types, enum coverage, or inheritance flags can ripple into parsing, AST layout/serialization, docs, diagnostics, pragma support, and target gating.
- `HasCustomParsing`/`HasCustomSerialization` defs are easy to desynchronize from handwritten parser/reader/writer code.
- `EnumArgument`/`VariadicEnumArgument` coverage flags matter for generated switch exhaustiveness; external enum handling is explicitly tracked.
- Subject rules are subtle: broadening `SubjectList` or `SubsetSubject` can silently change attribute acceptance and pragma applicability.
- Late-parsed attributes (`LateAttrParseStandard` / `LateAttrParseExperimentalExt`) are particularly risky because behavior depends on language mode and parsing context.
- Internal comments call out known hacks and limitations, e.g. `DeclBase`, incomplete `ImplicitObjectParameter` matching, and partial pragma/type-attribute support.

Study notes:
- Read this file in two passes: first the framework classes at the top, then concrete attribute defs by family.
- For any attribute of interest, inspect `Spellings`, `Args`, `Subjects`, `LangOpts`, `TargetSpecificAttr`, and `AdditionalMembers` together; that combination usually tells you whether behavior is parser-only, AST-backed, Sema-checked, or target/language restricted.
- Comments are high-signal here: many explain non-obvious ABI/serialization/parser constraints, especially around custom parsing, fake args, and target-specific spellings.
