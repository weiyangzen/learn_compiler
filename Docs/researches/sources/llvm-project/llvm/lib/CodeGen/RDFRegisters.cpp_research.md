# Research: sources/llvm-project/llvm/lib/CodeGen/RDFRegisters.cpp

Source group: `group-006298-b9396a13bf40`
Grouped report: `Docs/researches/groups/group-006298-b9396a13bf40_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/RDFRegisters.cpp`
- Purpose: provides physical-register/lane-mask machinery for RDF, including alias tests, unit extraction, regmask handling, canonical comparison/printing, and aggregate set operations over register units.
- Important symbols/config: `PhysicalRegisterInfo` precomputes `RegInfos`, `UnitInfos`, `MaskInfos`, and `AliasInfos`; key methods are `alias`, `getAliasSet`, `getUnits`, `mapTo`, `equal_to`, `less`, and `print`. `RegisterAggr` implements `insert`, `intersect`, `clear`, `hasAliasOf`, `hasCoverOf`, `clearIn`, and `makeRegRef`.
- Dependencies/integration: built on `TargetRegisterInfo`, `MCRegisterInfo`, lane masks, reg units, regmask operands discovered across the whole `MachineFunction`, and used throughout RDF graph/liveness code as the canonical physical-register abstraction.
- Risks/study notes: many operations are unit-based rather than register-name-based, which is necessary for subregister precision but easy to misuse; `mapTo` assumes the two registers are related by subregister relationships and will `unreachable` otherwise; `makeRegRef` reconstructs a representative register from units heuristically, so callers should treat it as a best canonicalization, not a semantic identity.
