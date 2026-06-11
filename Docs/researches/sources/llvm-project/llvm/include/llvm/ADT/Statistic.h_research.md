# Research: sources/llvm-project/llvm/include/llvm/ADT/Statistic.h

Source group: `group-006155-134b27f98158`
Grouped report: `Docs/researches/groups/group-006155-134b27f98158_research.md`

## `sources/llvm-project/llvm/include/llvm/ADT/Statistic.h`
- Purpose: lightweight global statistics counters, typically used by LLVM passes and emitted when stats are enabled.
- Important symbols: `TrackingStatistic` stores metadata plus atomic `Value` and lazy-registration state; `NoopStatistic` compiles all operations away; `Statistic` aliases one or the other based on `LLVM_ENABLE_STATS`; macros `STATISTIC` and `ALWAYS_ENABLED_STATISTIC` simplify declaration.
- Dependencies/integration: build-time enablement depends on `NDEBUG` and `LLVM_FORCE_ENABLE_STATS`; printing/reset/query APIs are declared `LLVM_ABI` here and defined elsewhere.
- Risks: comments require global/static storage duration; `GetStatistics` / `ResetStatistics` document concurrency caveats, so cross-thread reads/resets are only weakly synchronized; lazily calling `RegisterStatistic()` from mutators means initialization order matters.
- Study notes: focus on the compile-time split between real and noop counters, and on the atomic-but-relaxed update model intended for low-overhead instrumentation rather than strict synchronization.
