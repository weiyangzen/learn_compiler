# Research: sources/llvm-project/llvm/include/llvm/CodeGen/RDFRegisters.h

Source group: `group-006177-07a027578930`
Grouped report: `Docs/researches/groups/group-006177-07a027578930_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/RDFRegisters.h`
- Purpose: supporting register abstractions for RDF, including packed register/unit/mask IDs, aliasing, and aggregate set operations.
- Important symbols: `RegisterRef`, `PhysicalRegisterInfo`, `RegisterRefEqualTo`, `RegisterRefLess`, `RegisterAggr`, `RegisterAggrMap`, generic `IndexedSet`, and lane-mask printing helpers.
- Dependencies: `TargetRegisterInfo`, machine function, lane bitmasks, bit vectors, reg units.
- Integration role: provides the register-domain algebra used by RDF graph construction and liveness reasoning.
- Risks: `RegisterRef` encodes three kinds of identities in one integer namespace; lane-mask correctness is central; comparison intentionally depends on `PhysicalRegisterInfo`.
- Study notes: `RegisterAggr` is the key utility type. Understand `alias`, `hasCoverOf`, `intersect`, and `makeRegRef` before following RDF algorithms.
