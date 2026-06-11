# Research: sources/llvm-project/clang/lib/Sema/SemaAccess.cpp

Source group: `group-004964-6f0e39f4ac0e`
Grouped report: `Docs/researches/groups/group-004964-6f0e39f4ac0e_research.md`

## `sources/llvm-project/clang/lib/Sema/SemaAccess.cpp`
Purpose: C++ access-control engine for members, base classes, friendship, delayed dependent checks, and diagnostics. This is the core implementation behind `private`/`protected` semantics in name lookup, overload resolution follow-up, ctor/dtor access, base conversions, and friend declarations.

Important symbols/configuration:
- Local `AccessResult` (`AR_accessible`, `AR_inaccessible`, `AR_dependent`) mirrors `Sema` but excludes delayed state.
- `EffectiveContext` computes the privileged context stack of enclosing records/functions, including nested classes, friend functions, local classes, and implicit deduction guides.
- `AccessTarget` extends `AccessedEntity` with instance-context tracking, declaring-class resolution, and suppression/restoration helpers for pointer-to-member vs object access rules.
- `IsDerivedFromInclusive`, `MatchesFriend`, `GetFriendKind`, `GetProtectedFriendKind`, `HasAccess`, and `FindBestPath` implement the actual standard-driven access search over inheritance and friendship.
- `CheckAccess` / `CheckEffectiveAccess` are the main gates, handling delayed diagnostics and dependent contexts.
- Public `Sema` entrypoints include `CheckUnresolvedLookupAccess`, `CheckDestructorAccess`, `CheckConstructorAccess`, `CheckBaseClassAccess`, `CheckFriendAccess`, `CheckAddressOfMemberAccess`, `CheckLookupAccess`, and `IsSimplyAccessible`.

Dependencies:
- Depends on many AST nodes: `DeclCXX`, inheritance graphs, friend declarations, ObjC ivars, requires-expression bodies, templates, and overload expressions.
- Uses `DelayedDiagnostic` and `DependentDiagnostic` infrastructure to postpone access checks until a declaration or template instantiation context is known.
- Works closely with `ASTContext` canonicalization and type substitution.

Integration role:
- Centralizes access semantics for nearly every C++ semantic path that can name a member or convert across inheritance.
- Bridges parser/lookup results (`DeclAccessPair`, `LookupResult`) into final diagnostics or deferred checks.
- Also handles Objective-C ivar accessibility in `IsSimplyAccessible`, so it is not purely C++.

Risks:
- The logic is intentionally conservative in multiple `MightInstantiateTo` helpers; dependent/template cases may delay more than strictly necessary.
- Protected-member rules are subtle and spread across direct access, instance-context handling, and special diagnostics.
- There are explicit compatibility quirks for MSVC (`IsMicrosoftUsingDeclarationAccessBug`, static-member protected pointer-to-member behavior), which can complicate reasoning.
- Many algorithms assume canonical declarations and carefully maintained invariants; small refactors could silently break access path computation.

Study notes:
- Read top-down: `EffectiveContext` and `AccessTarget` first, then friendship matching, then `HasAccess`, then `FindBestPath`, then diagnostics, then the public `Sema` wrappers.
- The comments around [M1]-[M4] / [B1]-[B4] are the key map from standard wording to algorithm.
- Distinguish “natural access” of a member from access modified by inheritance paths; that split drives much of the implementation.
