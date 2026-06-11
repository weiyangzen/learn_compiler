# Research: sources/llvm-project/llvm/lib/Analysis/FunctionPropertiesAnalysis.cpp

Source group: `group-006253-dcace00363dd`
Grouped report: `Docs/researches/groups/group-006253-dcace00363dd_research.md`

## `sources/llvm-project/llvm/lib/Analysis/FunctionPropertiesAnalysis.cpp`
- Purpose: computes `FunctionPropertiesInfo` for a function, including CFG/instruction counts, optional detailed per-BB/call/operand statistics, loop aggregates, and optional IR2Vec embeddings; also provides printer/statistics passes and an incremental updater used around inlining-like CFG edits.
- Important symbols/config:
  - CLI knobs: `EnableDetailedFunctionProperties`, `BigBasicBlockInstructionThreshold`, `MediumBasicBlockInstructionThreshold`, `CallWithManyArgumentsThreshold`.
  - Core routines: `updateForBB`, `updateAggregateStats`, `getFunctionPropertiesInfo(...)`, `operator==`, `print`.
  - Incremental maintenance: `FunctionPropertiesUpdater::{FunctionPropertiesUpdater,getUpdatedDominatorTree,finish,isUpdateValid}`.
- Dependencies:
  - Analysis inputs: `DominatorTreeAnalysis`, `LoopAnalysis`, `ModuleAnalysisManagerFunctionProxy`, cached `IR2VecVocabAnalysis`.
  - IR/CFG helpers: `successors`, `succ_size`, `CondBrInst`, `SwitchInst`, `CallBase`, `IntrinsicInst`.
  - IR2Vec integration via `ir2vec::Embedder::create(...)`.
- Integration role:
  - `FunctionPropertiesAnalysis::run` materializes the analysis result for the new pass manager.
  - `FunctionPropertiesPrinterPass` and `FunctionPropertiesStatisticsPass` expose the data for diagnostics/statistics.
  - `FunctionPropertiesUpdater` tries to avoid full recomputation after inlining by subtracting/re-adding affected BB contributions and patching the dominator tree.
- Risks/quirks visible here:
  - BB size bucketing uses `TotalInstructionCount` instead of the current block’s size, so `Big/Medium/SmallBasicBlocks` classification appears cumulative rather than per-block.
  - `IntrinsicCount` is incremented with `++IntrinsicCount` instead of `+= Direction`, which makes decremental updates inconsistent.
  - The local operand-count macro is defined as `COUNT_OPERAND` but undefined as `CHECK_OPERAND`; harmless if unused later, but inconsistent.
- Study notes:
  - Reachability is explicit: only BBs reachable from function entry are counted.
  - Equality ignores vocabulary identity and compares embeddings with `approximatelyEquals`.
  - `getUses` intentionally treats externally visible functions as having at least one effective use.
