# Research: sources/llvm-project/llvm/lib/Analysis/TrainingLogger.cpp

Source group: `group-006260-6bfb08bc07c6`
Grouped report: `Docs/researches/groups/group-006260-6bfb08bc07c6_research.md`

## `sources/llvm-project/llvm/lib/Analysis/TrainingLogger.cpp`
- Purpose: emits JSON lines for MLGO-style feature, advice, context, observation, and reward logging.
- Important symbols: `Logger::writeHeader`, `switchContext`, `startObservation`, `endObservation`, `logRewardImpl`, and the constructor.
- Dependencies/configuration: uses `TensorSpec` JSON emission and writes directly to a `raw_ostream`.
- Integration role: serializes the schema header once, then observation-scoped records keyed by context and monotonically increasing per-context observation IDs.
- Risks: logging state is context-sensitive; calling reward logging without a started observation would rely on `ObservationIDs.find(CurrentContext)`. Output format is newline-delimited JSON plus tensor payload writes, so consumers must understand that mixed structure.
- Study notes: this file only handles metadata framing; actual tensor payload emission is elsewhere (`writeTensor`/base logger utilities).
