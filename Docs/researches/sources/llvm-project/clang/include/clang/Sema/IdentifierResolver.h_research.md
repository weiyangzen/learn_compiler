# Research: sources/llvm-project/clang/include/clang/Sema/IdentifierResolver.h

Source group: `group-004809-683868b96596`
Grouped report: `Docs/researches/groups/group-004809-683868b96596_research.md`

## `sources/llvm-project/clang/include/clang/Sema/IdentifierResolver.h`
- Purpose: lexical-scope name lookup structure tracking shadow chains for identifiers/declaration names.
- Important symbols: `IdentifierResolver` maps declaration names to either a single `NamedDecl*` or an `IdDeclInfo` vector, encoded through low-bit tagging in per-identifier frontend token info. The nested `iterator` also uses pointer tagging: either a direct `NamedDecl*` or an iterator into `IdDeclInfo::DeclsTy`.
- Dependencies/configuration: relies on `Preprocessor`, `LangOptions`, `Scope`, `DeclContext`, and declaration name infrastructure. The low-level representation is tightly coupled to identifier token info storage.
- Integration role: this is the fast path for lexical lookup/shadowing during parsing/Sema, separate from semantic lookup across contexts/bases/namespaces. APIs support add/remove/insert, scope checks, and importing top-level decls from external sources.
- Risks: pointer tagging and custom iterator representation are compact but brittle. Any misuse of tagged storage or failure to call `updatingIdentifier` / `readingIdentifier` consistently would corrupt lookup state. `isDeclInScope` has nuanced behavior depending on function/method vs non-function contexts.
- Study notes: distinguish this from `LookupResult`: `IdentifierResolver` tracks what names are currently in lexical scope; `LookupResult` models semantic lookup outcomes and ambiguity.
