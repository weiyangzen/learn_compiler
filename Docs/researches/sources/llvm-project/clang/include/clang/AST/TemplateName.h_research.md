# Research: sources/llvm-project/clang/include/clang/AST/TemplateName.h

Source group: `group-004775-11775e36ed06`
Grouped report: `Docs/researches/groups/group-004775-11775e36ed06_research.md`

## `sources/llvm-project/clang/include/clang/AST/TemplateName.h`
Purpose: defines the semantic representation of C++ template names, including direct template decls, dependent names, overloaded template sets, qualified sugar, and substituted/deduced forms.

Important symbols/configuration:
- `TemplateName` is a `PointerUnion` wrapper over `Decl *`, `UncommonTemplateNameStorage *`, `QualifiedTemplateName *`, or `DependentTemplateName *`.
- `NameKind` distinguishes `Template`, `OverloadedTemplate`, `AssumedTemplate`, `QualifiedTemplate`, `DependentTemplate`, `SubstTemplateTemplateParm`, `SubstTemplateTemplateParmPack`, `UsingTemplate`, and `DeducedTemplate`.
- `UncommonTemplateNameStorage` packs subtype metadata (`Kind`, `Index`, `Data`) in bitfields.
- Storage subclasses:
  - `OverloadedTemplateStorage` for arrays of `NamedDecl *`.
  - `SubstTemplateTemplateParmStorage` for a substituted template-template parameter with associated decl, index, optional pack index, and “final” flag.
  - `SubstTemplateTemplateParmPackStorage` for unexpanded template-template argument packs.
  - `DeducedTemplateStorage` for an underlying name plus deduced default arguments.
- Sugar nodes:
  - `QualifiedTemplateName` preserves qualifier plus optional written `template` keyword.
  - `DependentTemplateStorage` / `DependentTemplateName` preserve unresolved qualified template names via `IdentifierOrOverloadedOperator`.
- Important APIs: `getAsTemplateDecl`, `desugar`, `getUnderlying`, `getDependence`, `print`, `Profile`.

Dependencies:
- Uses dependence flags, nested-name-specifier support, optional unsigned helpers, folding sets, pointer unions, and `TemplateArgument`.
- Exposes `PointerLikeTypeTraits<TemplateName>` for LLVM containers.

Integration role:
- Core name abstraction used by types (`TemplateSpecializationType`), template arguments, and name lookup/sema machinery.
- Preserves both canonical meaning and source sugar where needed for diagnostics and AST fidelity.

Risks:
- Storage is densely encoded and highly variant-sensitive; incorrect `NameKind` interpretation would cascade widely.
- `getUnderlying()` only peels certain sugar (`SubstTemplateTemplateParm` here); callers needing full desugaring must use the right API.
- “Assumed template” and “deduced template” represent sema-specific states that downstream consumers must not confuse with resolved declarations.

Study notes:
- Separate “what template this denotes” from “how source wrote it”: `QualifiedTemplateName` and `DependentTemplateName` are mainly sugar/state carriers.
- The “final” substitution bit is notable: it controls whether resugaring/subst nodes are still needed later.
