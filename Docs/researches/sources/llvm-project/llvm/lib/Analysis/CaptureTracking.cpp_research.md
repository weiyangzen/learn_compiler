# Research: sources/llvm-project/llvm/lib/Analysis/CaptureTracking.cpp

Source group: `group-006250-953ecb832da1`
Grouped report: `Docs/researches/groups/group-006250-953ecb832da1_research.md`

## `sources/llvm-project/llvm/lib/Analysis/CaptureTracking.cpp`
- Purpose: determines whether pointer values are captured, optionally before a given instruction or with earliest-capture location tracking.
- Important symbols/config:
  - CLI/config: `capture-tracking-max-uses-to-explore`, stats `NumCaptured*`.
  - `CaptureTracker` base plus internal trackers:
    - `SimpleCaptureTracker`
    - `CapturesBefore`
    - `EarliestCaptures`
  - Public APIs:
    - `PointerMayBeCaptured(...)`
    - `PointerMayBeCapturedBefore(...)`
    - `FindEarliestCapture(...)`
    - `DetermineUseCaptureKind(...)`
  - Uses `CaptureComponents`/`CaptureResult`/`UseCaptureInfo` to distinguish address/provenance/return capture cases.
- Dependencies: `AliasAnalysis` capture metadata on calls, CFG reachability (`isPotentiallyReachable`), `DominatorTree`, `LoopInfo`, `ValueTracking`, pointer-related IR instructions/intrinsics.
- Integration role: shared utility for alias analysis and other optimizations that need escape reasoning.
- Risks:
  - Bails out conservatively on too many uses.
  - Non-instruction uses default to full capture.
  - Some instructions are treated specially with nuanced component-level capture semantics; clients must understand `WithoutRet` vs `WithRet`.
  - `CapturesBefore` relies on reachability pruning and same-function reasoning.
- Study notes: `DetermineUseCaptureKind()` is the semantic core; the rest of the file is graph traversal and stopping policy.
