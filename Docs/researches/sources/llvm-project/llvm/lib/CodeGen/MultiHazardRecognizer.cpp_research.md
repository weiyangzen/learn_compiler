# Research: sources/llvm-project/llvm/lib/CodeGen/MultiHazardRecognizer.cpp

Source group: `group-006297-f6d05d29e448`
Grouped report: `Docs/researches/groups/group-006297-f6d05d29e448_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/MultiHazardRecognizer.cpp`
Purpose: provides `MultiHazardRecognizer`, a thin wrapper that aggregates multiple `ScheduleHazardRecognizer` instances and presents them as one recognizer.

Important symbols/configuration: `AddHazardRecognizer` updates `MaxLookAhead`; `atIssueLimit`, `ShouldPreferAnother` use `llvm::any_of`; `getHazardType` returns the first non-`NoHazard` result; `PreEmitNoops` returns the maximum noop requirement across recognizers via `std::accumulate`.

Dependencies: only depends on the hazard-recognizer interface plus STL/ADT helpers. No CFG or register-state logic lives here.

Integration role: lets a target or pass compose independent hazard models without writing a bespoke merged recognizer. It forwards lifecycle/state calls (`Reset`, `EmitInstruction`, `AdvanceCycle`, `RecedeCycle`, `EmitNoop`) to all children.

Risks: semantics are intentionally simple but not neutral. `getHazardType` is first-hit wins, while noop counts are max-reduced; if recognizers have conflicting policies or hidden coupling, composition may not be associative or obviously correct.

Study notes: the file is small; the main thing to verify elsewhere is how recognizer ordering is chosen, since that affects which non-`NoHazard` result is observed first.
