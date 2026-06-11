# Research: sources/llvm-project/llvm/include/llvm/IR/GEPNoWrapFlags.h

Source group: `group-006201-4a97a4694ce2`
Grouped report: `Docs/researches/groups/group-006201-4a97a4694ce2_research.md`

## `sources/llvm-project/llvm/include/llvm/IR/GEPNoWrapFlags.h`
Purpose: compact representation of nowrap-style semantic flags on `getelementptr`.

Important symbols/configuration: flags are `inbounds`, `nusw`, and `nuw`, with the invariant that `inbounds` implies `nusw`. Factory helpers create canonical combinations; mutators remove individual properties while preserving invariants. `intersectForOffsetAdd()` and `intersectForReassociate()` compute safe flag propagation when combining/reassociating GEPs.

Dependencies/integration: used by GEP instructions/constant expressions and transforms that fold/reassociate address arithmetic.

Risks: the semantics are stricter than plain bitwise set membership. In particular, reassociation loses everything unless `nuw` survives, and dropping `inbounds` may also force dropping `nusw`. Treating these as ordinary flags is incorrect.

Study notes: this file encodes LangRef semantics directly in small helper methods; those helpers are the important part, not just the bit container.
