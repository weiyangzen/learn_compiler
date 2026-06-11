# Research: sources/llvm-project/llvm/lib/Target/Hexagon/HexagonSubtarget.cpp

Source group: `group-006515-fb5bf98003ef`
Grouped report: `Docs/researches/groups/group-006515-fb5bf98003ef_research.md`

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonSubtarget.cpp`
Purpose: runtime subtarget implementation handling CPU/feature parsing, automatic HVX-qfloat enablement, scheduler mutations, dependency-latency adjustment, HVX type classification, and opcode-to-intrinsic mapping. Important symbols/configuration include hidden opts for scheduling behavior (`enable-bsb-sched`, `enable-cur-sched`, `disable-hexagon-misched`, `sched-preds-closer`, `sched-retval-optimization`, `hexagon-check-bank-conflict`) and mutation classes `UsrOverflowMutation`, `HVXMemLatencyMutation`, `CallMutation`, and `BankConflictMutation`.

Dependencies/integration: ties together generated subtarget info, `HexagonInstrInfo`, `HexagonRegisterInfo`, scheduling DAG APIs, `Hexagon_MC` helpers, and HVX/architecture feature bits. Risks/study notes: it auto-adds `+hvx-qfloat` when HVX version is v68+ unless the feature was explicitly set, warns only in debug about simultaneous qfloat and IEEE HVX FP, rewrites scheduling latencies aggressively for `.new`-style zero-latency bundling, and bank-conflict avoidance only uses simple same-base/offset-bit heuristics.
