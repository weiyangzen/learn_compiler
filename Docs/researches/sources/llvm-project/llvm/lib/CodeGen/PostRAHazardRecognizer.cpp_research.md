# Research: sources/llvm-project/llvm/lib/CodeGen/PostRAHazardRecognizer.cpp

Source group: `group-006297-f6d05d29e448`
Grouped report: `Docs/researches/groups/group-006297-f6d05d29e448_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/PostRAHazardRecognizer.cpp`
Purpose: pass that runs a target post-RA hazard recognizer in simple top-down program order and inserts noops where required, without invoking a scheduler.

Important symbols/configuration: `PostRAHazardRecognizer::run` gets a target recognizer from `CreateTargetPostRAHazardRecognizer`, queries `PreEmitNoops` before each instruction, inserts them via `TII->insertNoops`, then calls `EmitInstruction` and advances cycle at issue limit; statistic `NumNoops` counts inserted noops.

Dependencies: uses `ScheduleHazardRecognizer`, `TargetInstrInfo`, `MachineLoopInfo`, and pass plumbing for both legacy and new PMs.

Integration role: provides hazard handling for targets that need recognizer behavior even without normal post-RA scheduling, and explicitly handles hazards at the start of basic blocks/regions by never resetting the recognizer between blocks.

Risks: global top-down traversal is deliberate and differs from scheduler region behavior; targets that assume resets between regions would need to ensure their recognizer semantics tolerate this. The pass does nothing if the target returns no recognizer.

Study notes: the key design point is in the file comment and implementation match: no recognizer reset across blocks, so block-entry hazards are modeled continuously rather than per-region.
