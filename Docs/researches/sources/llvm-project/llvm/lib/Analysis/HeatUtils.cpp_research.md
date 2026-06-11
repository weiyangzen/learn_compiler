# Research: sources/llvm-project/llvm/lib/Analysis/HeatUtils.cpp

Source group: `group-006253-dcace00363dd`
Grouped report: `Docs/researches/groups/group-006253-dcace00363dd_research.md`

## `sources/llvm-project/llvm/lib/Analysis/HeatUtils.cpp`
- Purpose: small utility layer for mapping block/call frequencies to a fixed heat-color palette.
- Important symbols:
  - Static palette: `HeatPalette[100]`.
  - Query helpers: `getNumOfCalls`, `getMaxFreq`, `getHeatColor(uint64_t,uint64_t)`, `getHeatColor(double)`.
- Dependencies:
  - `BlockFrequencyInfo` for per-BB frequencies.
  - `CallInst` inspection and `<cmath>` for logarithmic scaling.
- Integration role:
  - Intended for visualization/printing code that wants a stable hex color for “hotness” based on profiling or heuristics.
- Risks/quirks visible here:
  - `getNumOfCalls` only counts `CallInst` users of the callee, so it ignores `InvokeInst`, `CallBrInst`, indirect references, and casts/aliases.
  - `getHeatColor(Freq, MaxFreq)` uses `log2(MaxFreq)` as a denominator; `MaxFreq == 1` makes that zero, which is numerically fragile.
- Study notes:
  - Frequency is clamped to `MaxFreq` before scaling.
  - The palette is discrete, so the floating-point overload just chooses the nearest palette entry after clamping to `[0,1]`.
