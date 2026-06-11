# Research: sources/llvm-project/clang/include/clang/AST/DeclarationName.h

Source group: `group-004769-aea620a4fe91`
Grouped report: `Docs/researches/groups/group-004769-aea620a4fe91_research.md`

## `sources/llvm-project/clang/include/clang/AST/DeclarationName.h`
- Purpose: compact, uniqued representation of declaration names across C, C++, and Objective-C, including identifiers, selectors, constructors/destructors, conversion operators, overloaded operators, literal operators, deduction guides, and using-directives.
- Important symbols:
  - `DeclarationName`: tagged-pointer value type with low-bit `StoredNameKind` encoding.
  - Extra storage nodes in `detail`: `CXXSpecialNameExtra`, `CXXDeductionGuideNameExtra`, `CXXOperatorIdName`, `CXXLiteralOperatorIdName`.
  - `DeclarationNameTable`: ASTContext-owned uniquing table for special C++ names and literal/deduction-guide names.
  - `DeclarationNameLoc` and `DeclarationNameInfo`: attach source/type location payload for names that need more than a token location.
  - `AssumedTemplateStorage`: uncommon template-name storage carrying a `DeclarationName`.
- Dependencies/configuration:
  - Depends on `TypeBase`, `IdentifierTable`, `OperatorKinds`, diagnostics, and `FoldingSet`.
  - Relies on strict pointer alignment (`>= 8`) so low tag bits are available; several `static_assert`s enforce this ABI/storage contract.
  - Integrates with LLVM containers through `DenseMapInfo<DeclarationName>` and `PointerLikeTypeTraits`.
- Integration role:
  - Acts as the common name token across declarations, lookups, diagnostics, printing, template-name handling, and selector/operator modeling.
  - `DeclarationNameTable` centralizes uniquing so names with semantic payloads compare by pointer identity.
  - `DeclarationNameInfo` is the spelling/loc bundle used where a raw `DeclarationName` is insufficient.
- Risks / sharp edges:
  - The representation depends on exact enum/value alignment among `StoredNameKind`, `NameKind`, `DeclarationNameExtra::ExtraKind`, and selector flags; the comments spell out invariants that are easy to break during refactors.
  - Low-level pointer tagging means accidental misuse of alignment or opaque-pointer conversions would be catastrophic.
  - Some APIs assume the caller already knows the name kind and only guard misuse with `assert`.
  - `operator==` is raw pointer/integer equality; semantic equivalence is only valid because of the uniquing model.
- Study notes:
  - This file is worth reading alongside the comments on enum layout; they explain why Clang can encode many name kinds in one word.
  - Focus on the split between semantic identity (`DeclarationName`) and source spelling (`DeclarationNameInfo`).
