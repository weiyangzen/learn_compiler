# Research: sources/llvm-project/clang/include/clang/ExtractAPI/DeclarationFragments.h

Source group: `group-004801-f2a51d5cbbeb`
Grouped report: `Docs/researches/groups/group-004801-f2a51d5cbbeb_research.md`

## `sources/llvm-project/clang/include/clang/ExtractAPI/DeclarationFragments.h`
Purpose: defines the tokenized declaration-fragment model used to describe symbol declarations in a syntax/semantics-aware way, plus builders for generating fragments from Clang AST nodes.

Important symbols/configuration:
- `DeclarationFragments::FragmentKind` tags syntax roles such as `Keyword`, `Identifier`, `TypeIdentifier`, `GenericParameter`, Objective-C parameter roles, and raw `Text`.
- `Fragment` stores spelling, kind, optional precise identifier, and optional `Decl*`.
- `append`/`insert` aggressively merge adjacent `Text` fragments to keep output compact.
- `AccessControl` is a small wrapper defaulting to `"public"`.
- `FunctionSignature` stores parameter names/fragments and return-type fragments.
- `DeclarationFragmentsBuilder` exposes a large static API for producing fragments for namespaces, variables, functions, tags, C++/ObjC declarations, templates, macros, typedefs, and subheadings.
- Templated `getFunctionSignature` shares logic across function-like declarations and special-cases function templates whose return type initially prints as `"type-parameter..."`.

Dependencies:
- Deeply tied to Clang AST type/decl APIs, `MacroInfo`, qualifiers, template arguments, and printing policies.

Integration role:
- Supplies structured declaration text for every `APIRecord` in `ExtractAPIVisitor`.
- Also provides access-control and signature metadata reused by serializers.

Risks:
- Text-fragment merging changes iterator/position expectations; callers using indices like `replace(..., Position)` must understand normalization.
- The template return-type spelling patch in `getFunctionSignature` is narrow and string-based.
- Many builders are declaration-kind specific; omissions or inconsistent formatting across kinds are easy to introduce.

Study notes:
- The fragment model is richer than plain pretty-printing: it is designed for downstream serialization/highlighting.
- Read this together with `API.h` fields `Declaration`, `SubHeading`, and `FunctionSignature`.
