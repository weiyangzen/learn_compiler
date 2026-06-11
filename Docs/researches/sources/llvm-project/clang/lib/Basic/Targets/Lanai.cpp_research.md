# Research: sources/llvm-project/clang/lib/Basic/Targets/Lanai.cpp

Source group: `group-004853-d5e3e73f9668`
Grouped report: `Docs/researches/groups/group-004853-d5e3e73f9668_research.md`

## `sources/llvm-project/clang/lib/Basic/Targets/Lanai.cpp`
- Purpose: Implements Lanai register naming/aliasing, CPU validation, feature reporting, and macro emission.
- Important symbols/config: register table names `r0`-`r31`; aliases map ABI roles like `pc`, `sp`, `fp`, `rv`, `rr1`, `rr2`, `rca`; only CPU `v11` is accepted and maps to `CK_V11`; `getTargetDefines()` emits `__lanai__` and `__LANAI_V11__`.
- Dependencies/integration: almost no parser or generated-table dependency; feature model is a single `"lanai"` boolean.
- Risks: `getTargetDefines()` treats `CK_NONE` as unreachable, so any future default/invalid CPU path must ensure `setCPU()` or constructor state prevents it.
- Study notes: this is a very small target; most interesting details are ABI register aliases rather than feature logic.
