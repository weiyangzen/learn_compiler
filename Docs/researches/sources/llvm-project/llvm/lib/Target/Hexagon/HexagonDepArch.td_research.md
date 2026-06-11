# Research: sources/llvm-project/llvm/lib/Target/Hexagon/HexagonDepArch.td

Source group: `group-006503-71c03ed920b3`
Grouped report: `Docs/researches/groups/group-006503-71c03ed920b3_research.md`

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonDepArch.td`
Purpose: generated TableGen feature declarations that expose Hexagon architecture-version predicates to instruction definitions and assembler matching.

Important symbols/configuration:
- For each architecture version (`V5`…`V81`):
  - `ArchV* : SubtargetFeature<...>` sets `HexagonArchVersion`.
  - `HasV* : Predicate<"HST->hasV*Ops()">, AssemblerPredicate<(all_of ArchV*)>` binds C++ subtarget predicates and assembler gating.

Dependencies/integration:
- Consumed by TableGen-generated instruction/predicate machinery.
- Relies on `HexagonSubtarget` exposing matching `hasV*Ops()` methods and a `HexagonArchVersion` field of `Hexagon::ArchEnum`.

Integration role:
- This is the declarative bridge between architecture version selection and per-instruction availability in both compiler and assembler.
- Because it is auto-generated, it should track the authoritative architecture list rather than be hand-edited.

Risks:
- Sync risk with `HexagonDepArch.h` and subtarget methods: new architectures require coordinated updates across enum mapping, generated predicates, and subtarget implementation.
- Generated nature means local edits would be lost.

Study notes:
- Useful mainly for understanding how versioned instruction predicates are exposed in TableGen.
- The pattern is uniform; one example is enough to infer the rest.
