# Research: sources/llvm-project/llvm/include/llvm/Support/WithColor.h

Source group: `group-006238-e52267ade57e`
Grouped report: `Docs/researches/groups/group-006238-e52267ade57e_research.md`

## `sources/llvm-project/llvm/include/llvm/Support/WithColor.h`
RAII coloring helper layered on `raw_ostream`, with symbolic `HighlightColor` and policy `ColorMode`. Core API is `WithColor`, its static convenience emitters (`error`, `warning`, `note`, `remark`), `colorsEnabled`, `changeColor`, `resetColor`, and pluggable global `AutoDetectFunction`; templated `operator<<` forwards payloads through the wrapped stream. It integrates diagnostic output with LLVM’s stream/color model; risks are global auto-detect state, dependence on underlying stream color capability, and destructor-driven reset behavior that callers must respect.
