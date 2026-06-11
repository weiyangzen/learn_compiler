# Research: sources/llvm-project/llvm/include/llvm/Analysis/Utils/TrainingLogger.h

Source group: `group-006163-537902d015ad`
Grouped report: `Docs/researches/groups/group-006163-537902d015ad_research.md`

## `sources/llvm-project/llvm/include/llvm/Analysis/Utils/TrainingLogger.h`
- **Purpose:** Implements a streaming binary-ish logger for MLGO-style feature/reward datasets with JSON framing and raw tensor payloads.
- **Important symbols/configuration:** `Logger` owns `raw_ostream`, `FeatureSpecs`, `RewardSpec`, `IncludeReward`, `ObservationIDs`, and `CurrentContext`. Core APIs: constructor, `switchContext`, `startObservation`, `endObservation`, `flush`, `logReward<T>()`, `logTensorValue()`. Private helpers `writeHeader`, `writeTensor`, `logRewardImpl`.
- **Dependencies:** `TensorSpec`, JSON support, `LLVMContext`, `StringMap`, smart pointers, optional/vector, compile-time config.
- **Integration role:** Logging backend for training data collection from optimization passes. It serializes a schema header plus per-context/per-observation raw feature tensors and optional rewards.
- **Risks:** Protocol is stateful and positional: callers must log each feature exactly once per observation in spec order. The format mixes text JSON records with raw bytes, so consumers must use tensor sizes from the header rather than newline parsing. `IncludeReward` changes legal API usage.
- **Study notes:** The comments define the wire format in detail; that is effectively the ABI of this utility. `ObservationIDs` track per-context observation numbering.
