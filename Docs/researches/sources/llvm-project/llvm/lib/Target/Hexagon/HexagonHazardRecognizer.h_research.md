# Research: sources/llvm-project/llvm/lib/Target/Hexagon/HexagonHazardRecognizer.h

Source group: `group-006509-b1e2ad9f18a9`
Grouped report: `Docs/researches/groups/group-006509-b1e2ad9f18a9_research.md`

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonHazardRecognizer.h`
- Purpose: declaration of the Hexagon post-RA hazard recognizer and its packet-local bookkeeping.
- Important symbols/config: owns `DFAPacketizer *Resources`, `const HexagonInstrInfo *TII`, per-packet preference state (`UsesDotCur`, `UsesLoad`, `PrefVectorStoreNew`) and `SmallSet<unsigned, 8> RegDefs`; exposes the standard `ScheduleHazardRecognizer` callbacks.
- Dependencies: includes `HexagonInstrInfo.h`, `HexagonSubtarget.h`, `DFAPacketizer.h`, and `ScheduleHazardRecognizer.h`; constructor obtains the DFA packetizer from `HexagonSubtarget::createDFAPacketizer`.
- Integration role: interface layer used by the scheduler; the implementation file supplies all behavior, while this header defines the target-specific state contract.
- Risks: include guard name uses `HEXAGONPROFITRECOGNIZER` instead of `HEXAGONHAZARDRECOGNIZER`; harmless if unique, but it is a maintenance smell. `RegDefs` stores `unsigned` rather than `Register`, reflecting older APIs and worth watching during refactors.
- Study notes: comments explain the intended preferences well, especially `.cur` and `.new` store handling; use this header as a map before reading the `.cpp`.
