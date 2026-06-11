# Research: sources/llvm-project/clang/include/clang/AST/DeclBase.h

Source group: `group-004766-0bf6011a2a7f`
Grouped report: `Docs/researches/groups/group-004766-0bf6011a2a7f_research.md`

## `sources/llvm-project/clang/include/clang/AST/DeclBase.h`

- **Purpose:** Core AST declaration infrastructure for Clang. This header defines `Decl` as the universal base for declarations and `DeclContext` as the container/lookup interface for declaration-bearing scopes. It also defines supporting lookup/redeclaration iterators, declaration namespace flags, module ownership/visibility state, and dense bitfield layouts reused by many concrete decl subclasses.

- **Important symbols and configuration:**
  - `enum AvailabilityResult`: normalized availability status for attributes such as introduced/deprecated/unavailable.
  - `class Decl`: stores source location, kind (`Decl::Kind` via `DeclNodes.inc`), semantic vs lexical context, attribute presence, used/referenced/implicit/invalid flags, access control, module ownership, identifier namespace bits, cached linkage, and AST-file ownership state.
  - `Decl::IdentifierNamespace`: bitmask model for name lookup buckets (`IDNS_Label`, `IDNS_Tag`, `IDNS_Type`, `IDNS_Ordinary`, `IDNS_Namespace`, ObjC/OpenMP/friend/local-extern/operator variants). This is a central policy surface for lookup behavior.
  - `Decl::ModuleOwnershipKind`: fine-grained visibility states for modules (`Unowned`, `Visible`, `VisibleWhenImported`, `VisiblePromoted`, `ReachableWhenImported`, `ModulePrivate`).
  - Attribute APIs: `setAttrs`, `getAttrs`, `addAttr`, `dropAttrs`, `specific_attrs<T>()`.
  - Redeclaration APIs: `getCanonicalDecl`, `getPreviousDecl`, `getMostRecentDecl`, `redecl_iterator`.
  - Context APIs: `getDeclContext`, `getLexicalDeclContext`, `setDeclContext`, `setLexicalDeclContext`, `getTranslationUnitDecl`, `getParentFunctionOrMethod`.
  - Module/import state: `setFromASTFile`, `setOwningModuleID`, `getOwningModule`, visibility helpers.
  - `DeclListNode` and `DeclContextLookupResult`: compact linked lookup result representation for `NamedDecl` lookup tables.
  - `class DeclContext`: maintains lexical child list (`FirstDecl`/`LastDecl`), lookup map (`StoredDeclsMap *LookupPtr`), external/lazy lookup flags, and many specialized bitfield overlays for derived decl types (`NamespaceDecl`, `TagDecl`, `EnumDecl`, `RecordDecl`, `FunctionDecl`, `ObjCMethodDecl`, etc.).

- **Dependencies visible here:**
  - Clang AST/basic types: `DeclarationName`, `DeclID`, `SourceLocation`, `IdentifierTable`, `LangOptions`, `Specifiers`, selector-location support, attr iteration.
  - LLVM containers/utilities: `PointerIntPair`, `PointerUnion`, iterator helpers, casting, `VersionTuple`, `PrettyStackTrace`.
  - Strong coupling to concrete AST nodes generated through `DeclNodes.inc`; this header is foundational rather than standalone.

- **Integration role:**
  - This file is the ABI-shaping base layer for nearly every declaration node in Clang AST.
  - `Decl` links nodes into lexical declaration chains and also carries semantic-lookup metadata.
  - `DeclContext` owns local declaration traversal and name lookup behavior, including lazy/external storage paths used by modules/PCH/AST import.
  - The specialized bitfield unions show this header is also a memory-layout optimization boundary: many concrete decl classes depend on these exact packed fields for footprint and serialization compatibility.
  - LLVM casting support at the end integrates `Decl`/`DeclContext` with `isa`/`cast` across the mixed inheritance model.

- **Risks / tricky areas:**
  - **Memory/layout sensitivity:** many comments warn that adding bits requires updating counts/accessors; several static assertions enforce `<= 8` byte overlays. Small edits can silently break AST size, serialization, or subclass expectations.
  - **Semantic vs lexical context split:** `DeclCtx` may be either a single `DeclContext*` or `MultipleDC*`; code that assumes one context can mis-handle out-of-line definitions.
  - **Identifier namespace mutation:** helpers like `setLocalExternDecl` and `setObjectOfFriendDecl` rewrite lookup classification; bugs here would surface as subtle lookup/redeclaration errors.
  - **Module visibility state:** `ModuleOwnershipKind` interacts with imported/local storage and serialization rules; comments note some states should never serialize.
  - **Lazy/external lookup invariants:** `LookupPtr`, reconciliation flags, and external storage flags imply strict invariants around when lookup maps are complete.
  - **Redeclaration customization:** subclasses must override `getNextRedeclarationImpl` / related methods correctly or iteration/canonicalization breaks.

- **Study notes:**
  - Read this file as two intertwined systems: `Decl` for per-node identity/state, and `DeclContext` for scope membership and lookup.
  - The bitfield blocks are effectively a compact schema for many downstream decl classes; following one concrete class like `FunctionDecl` from these bits into its full definition is a good next step.
  - The lookup path to study next is `DeclContext::lookup`, `buildLookup`, `makeDeclVisibleInContext`, and `StoredDeclsMap` implementation in corresponding `.cpp` files.
  - For module behavior, track `FromASTFile`, owning-module storage, and visibility helpers together; they form the imported/local declaration visibility model.
