# Research: sources/llvm-project/clang/lib/AST/TypePrinter.cpp

Source group: `group-004841-7399285234f2`
Grouped report: `Docs/researches/groups/group-004841-7399285234f2_research.md`

## `sources/llvm-project/clang/lib/AST/TypePrinter.cpp`

Purpose: implements Clang AST type pretty-printing. `TypePrinter` decomposes output into `printBefore` / placeholder / `printAfter`, which is what makes C/C++ declarator syntax printable for nested pointers, arrays, functions, references, attributes, templates, ObjC types, HLSL/vector/matrix forms, and qualifiers.

Important symbols/configuration:
- RAII policy mutators: `IncludeStrongLifetimeRAII`, `ParamPolicyRAII`, `DefaultTemplateArgsPolicyRAII`, `ElaboratedTypePolicyRAII` temporarily override `PrintingPolicy` flags.
- `TypePrinter::canPrefixQualifiers` is a key decision point: it decides whether qualifiers can be emitted as `const T` vs after declarators like `T * const`, with recursive handling for arrays / pack indexing / substituted types.
- `printBefore` / `printAfter` dispatch on `Type::TypeClass` via `TypeNodes.inc`; most printer logic is type-specific methods such as `printPointerBefore`, `printFunctionProtoAfter`, `printAttributedAfter`, `printTemplateId`, `printTagType`.
- `FunctionProtoType::printExceptionSpecification`, `getParameterABISpelling`, and `TypePrinter::printFunctionAfter` encode ABI- and frontend-visible spellings for calling conventions, noexcept/throw, SME attributes, parameter ABI markers, and effect attributes.
- Template printing is centralized in `printTemplateArgumentList` / `printTo`, including suppression of default template args and token-splitting for `>>`.
- `Qualifiers::print`, `Qualifiers::getAddrSpaceAsString`, and `PointerAuthQualifier::print` are low-level qualifier spellings reused by type printing.
- `QualType::print`, `QualType::getAsStringInternal`, and `operator<<(raw_ostream&, QualType)` are the public integration entry points.

Dependencies:
- Heavy AST surface area: `Type`, `QualType`, `Decl*`, `Expr`, `TemplateArgument`, `NestedNameSpecifier`, `Attr`, `FunctionType`, `ASTContext`, `PrintingPolicy`.
- Generated enums/tables: `TypeNodes.inc`, `TransformTypeTraits.def`, `AttrList.inc`.
- LLVM utilities: `SaveAndRestore`, `DenseMap`, `SmallString`, `raw_ostream`.

Integration role:
- This is the canonical source-to-text path for many diagnostics, AST dumps, pretty-printing, and ABI-adjacent textual spellings of attributed types and function types.
- It bridges semantic AST forms to user-facing syntax, including desugared/canonical printing controlled by `PrintingPolicy`.

Risks:
- Output correctness is very precedence-sensitive; placeholder emptiness and parenthesization (`HasEmptyPlaceHolder`) are easy regression points for arrays/functions/references/member pointers.
- Multiple duplicated attribute spellings exist across qualifiers, `AttributedType`, and function ext-info; mismatches can cause double-printing or silent omission.
- ABI- or frontend-specific spellings are scattered across switches; adding new `TypeClass`, calling convention, attribute, or target qualifier requires touching several switches.
- Some comments explicitly note incompleteness or hacks (`FIXME` around vectors, alias-template CTAD, annotate_type args, canonical spelling choices).

Study notes:
- Read this file through the declarator model: specifier prefix, placeholder, suffix.
- Track policy flags carefully; many behaviors are policy-driven rather than inherent to the type.
- The most important branches for understanding bugs are qualifier placement, function proto printing, attributed type printing, and template argument suppression.
