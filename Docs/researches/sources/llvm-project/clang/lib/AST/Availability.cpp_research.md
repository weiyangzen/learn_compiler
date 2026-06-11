# Research: sources/llvm-project/clang/lib/AST/Availability.cpp

Source group: `group-004821-7bc49452a466`
Grouped report: `Docs/researches/groups/group-004821-7bc49452a466_research.md`

## `sources/llvm-project/clang/lib/AST/Availability.cpp`
- Purpose: computes merged symbol availability information across redeclarations and containing declaration contexts.
- Important symbols: internal `AvailabilitySet`, `createInfoForDecl`, `AvailabilityInfo::mergeWith`, and `AvailabilityInfo::createFromDecl`.
- Dependencies/integration: consumes `AvailabilityAttr`, `UnavailableAttr`, `DeprecatedAttr`, `Decl::redecls()`, enclosing `DeclContext`s, and target platform name from `ASTContext::getTargetInfo()`.
- Integration role: lets semantic consumers ask “what is the effective availability of this declaration on the current target platform?” while also propagating unconditional deprecated/unavailable state from any redeclaration or enclosing context.
- Risks/study notes: per-platform data is accumulated internally but `createFromDecl` only returns the entry for the current target platform; merge semantics are asymmetric by field (`Introduced` takes max, `Deprecated/Obsoleted` prefer smallest non-empty version), so version conflicts collapse by policy rather than retaining provenance.
