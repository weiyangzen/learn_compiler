# Research: sources/llvm-project/llvm/lib/ExecutionEngine/RuntimeDyld/RuntimeDyldCheckerImpl.h

Source group: `group-006338-be06e308a925`
Grouped report: `Docs/researches/groups/group-006338-be06e308a925_research.md`

## `sources/llvm-project/llvm/lib/ExecutionEngine/RuntimeDyld/RuntimeDyldCheckerImpl.h`
Purpose: declares the internal checker implementation API and the callback contract used by the expression evaluator.

Important symbols/configuration:
- `TargetFlagsType = uint8_t` carries target-specific symbol metadata into checker logic.
- Constructor requires five callbacks:
  - symbol validity
  - symbol info
  - section info
  - stub info
  - GOT info
- Private helpers expose local/remote symbol addresses, raw memory reads, symbol contents, target triple adjustment, and section/stub/GOT address lookup.

Dependencies/integration:
- Includes `RuntimeDyldImpl.h`, so checker code can work with RuntimeDyld section/symbol abstractions.
- `RuntimeDyldCheckerExprEval` is a friend and directly consumes this API.

Risks:
- Header declares `lookup` and `getSectionLoadAddress` but this subset does not show implementations; readers should not assume they are active unless found elsewhere.
- Callback-heavy design means correctness depends on caller-provided metadata more than on internal state.

Study notes:
- This header is the clean summary of what the checker needs from a loaded object environment.
