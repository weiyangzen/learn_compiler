# Research: sources/llvm-project/clang/include/clang/AST/DependentDiagnostic.h

Source group: `group-004769-aea620a4fe91`
Grouped report: `Docs/researches/groups/group-004769-aea620a4fe91_research.md`

## `sources/llvm-project/clang/include/clang/AST/DependentDiagnostic.h`
- Purpose: stores diagnostics that are generated in dependent contexts and may only be emitted after template instantiation context is known.
- Important symbols:
  - `DependentDiagnostic`: currently models access-control diagnostics, storing location, member/non-member flag, access specifier, target decl, naming class, base object type, and a `PartialDiagnostic`.
  - `DeclContext::ddiag_iterator` and `DeclContext::ddiags()`: forward iteration over dependent diagnostics attached to a dependent `DeclContext`.
- Dependencies/configuration:
  - Depends on `DeclBase`, `DeclContextInternals`, `Type`, `PartialDiagnostic`, `SourceLocation`, `Specifiers`.
  - Uses `DiagnosticStorage`/`PartialDiagnostic` for deferred message payload and `DependentStoredDeclsMap` as the backing decl-context storage hook.
- Integration role:
  - Bridges semantic analysis and later instantiation: Sema can record “maybe-diagnostic” state rather than immediately diagnosing template-dependent accesses.
  - The decl-context iterator makes deferred diagnostics part of dependent-context metadata rather than part of a specific expression node.
- Risks / sharp edges:
  - The public API currently exposes only the `Access` kind, so the design is specialized even though the class shape suggests future extension.
  - `getKind()` always returns `Access`; adding new kinds later would require storage/layout evolution.
  - `DeclContext::ddiags()` asserts dependent context, so callers must already have done the semantic check.
  - Linked-list iteration via `NextDiagnostic` is simple but can be fragile if mutation/lifetime rules are violated elsewhere.
- Study notes:
  - Small header, but it reveals an important Clang pattern: defer diagnostics by storing semantic facts plus a partially formatted diagnostic object.
  - The friend relationships show this is tightly coupled to `DeclContext` internals, not a general-purpose diagnostic container.
