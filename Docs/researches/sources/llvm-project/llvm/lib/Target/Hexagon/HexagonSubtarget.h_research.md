# Research: sources/llvm-project/llvm/lib/Target/Hexagon/HexagonSubtarget.h

Source group: `group-006515-fb5bf98003ef`
Grouped report: `Docs/researches/groups/group-006515-fb5bf98003ef_research.md`

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonSubtarget.h`
Purpose: declaration of the Hexagon subtarget state and its scheduling/type-query surface. Important fields are feature booleans for HVX widths, packetization, long calls, small data, IEEE/qfloat HVX FP, and architecture-version members `HexagonArchVersion`/`HexagonHVXVersion`; important APIs include architecture predicates (`hasV*Ops`, `useHVXV*Ops`), scheduler hooks, HVX type classification, vector-length/alignment queries, and intrinsic lookup.

Dependencies/integration: owns `HexagonInstrInfo`, `HexagonTargetLowering`, `HexagonSelectionDAGInfo`, `HexagonFrameLowering`, and itinerary data; nested mutation structs declared here are instantiated in the scheduler and target machine. Study note: this header is the central feature contract used throughout the target, especially for generation gating such as qfloat, bf16, and tiny-core behavior.
