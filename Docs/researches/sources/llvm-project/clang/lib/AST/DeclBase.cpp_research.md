# Research: sources/llvm-project/clang/lib/AST/DeclBase.cpp

Source group: `group-004828-37290fe3e2f9`
Grouped report: `Docs/researches/groups/group-004828-37290fe3e2f9_research.md`

## `sources/llvm-project/clang/lib/AST/DeclBase.cpp`
- Purpose: core implementation for `Decl` and `DeclContext`, especially allocation/layout, ownership/module tracking, attribute plumbing, availability checks, and declaration-context lookup infrastructure.
- Important symbols:
  - `Decl::operator new(...)` has two storage schemes: deserialized decls get an 8-byte prefix carrying `GlobalDeclID` plus high 16 bits for owning module ID; locally-created decls may prepend a `Module *` when `trackLocalOwningModule()` is enabled.
  - `getGlobalID`, `getOwningModuleID`, `setOwningModuleID` encode/decode that packed prefix and enforce the current `2^16` module-ID ceiling.
  - `setLexicalDeclContext`, `setDeclContextsImpl`, `MultipleDC` manage semantic vs lexical context splits.
  - `getAvailability` / `CheckAvailability` interpret `DeprecatedAttr`, `UnavailableAttr`, `AvailabilityAttr` against target platform/min version and app-extension rewriting.
  - `getIdentifierNamespaceForKind` is a central kind-to-name-lookup classification table.
- Dependencies/configuration:
  - Heavy reliance on `ASTContext`, `ExternalASTSource`, `Module`, `LangOptions`, `TargetInfo`, `Attr` subclasses, and `DeclNodes.inc` codegen tables.
  - Behavior changes under language options such as `trackLocalOwningModule`, `AppExt`, `CPlusPlus`, strict flex-array levels, and module support.
- Integration role:
  - This is the AST declaration backbone: other AST decl implementations depend on its allocation ABI, lookup maps (`StoredDeclsMap`), lazy external loading, mutation notifications, and contextual queries like dependent-context and module/unit membership.
  - It also bridges deserialized AST state into live lookup via `LoadLexicalDeclsFromExternalStorage`, external visible storage reconciliation, and `ExternalASTSource::{SetExternalVisibleDeclsForName,...}`.
- Risks:
  - Packed prefix storage is ABI-sensitive and limited by the 48-bit decl ID / 16-bit module ID split.
  - Lookup visibility rules are subtle: `shouldBeHidden`, transparent contexts, inline namespaces, and friend/local-extern handling can easily create name-lookup regressions.
  - `setLexicalDeclContext` mutates module ownership for non-AST-file decls; incorrect use can desynchronize context/ownership invariants.
  - Availability diagnostics depend on target environment matching logic and can be wrong if platform/env names diverge.
- Study notes:
  - Follow the lifecycle: allocation -> context assignment -> visibility insertion -> lazy lookup/external reconciliation.
  - The `DeclContext` section is the main lookup engine; read `buildLookup`, `lookupImpl`, and `makeDeclVisibleInContextWithFlags` together.
  - `isFlexibleArrayMemberLike` is policy-heavy and mixes AST shape, language mode, and source-origin filtering.
