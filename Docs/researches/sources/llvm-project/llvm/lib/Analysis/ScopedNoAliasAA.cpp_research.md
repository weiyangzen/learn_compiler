# Research: sources/llvm-project/llvm/lib/Analysis/ScopedNoAliasAA.cpp

Source group: `group-006260-6bfb08bc07c6`
Grouped report: `Docs/researches/groups/group-006260-6bfb08bc07c6_research.md`

## `sources/llvm-project/llvm/lib/Analysis/ScopedNoAliasAA.cpp`
- Purpose: implements metadata-driven alias and mod/ref disambiguation for `!alias.scope` / `!noalias`.
- Important symbols: `EnableScopedNoAlias` CLI flag, `ScopedNoAliasAAResult::alias`, `getModRefInfo` overloads, `collectScopedDomains`, `mayAliasInScopes`, `collectMDInDomain`, plus new/legacy pass wrappers.
- Dependencies/configuration: reads `MemoryLocation` AA tags and instruction metadata via `LLVMContext::MD_alias_scope` / `MD_noalias`; uses `SmallPtrSet` and `set_is_subset`.
- Integration role: a lightweight AA result that can return `NoAlias` or `NoModRef` when one side’s noalias scopes are a superset of the other side’s alias scopes within a domain.
- Risks: precision depends entirely on correct metadata attachment. If metadata is absent, malformed, or disabled via `-enable-scoped-noalias=false`, everything collapses to conservative answers.
- Study notes: the key rule is domain-local superset checking, not raw metadata equality.
