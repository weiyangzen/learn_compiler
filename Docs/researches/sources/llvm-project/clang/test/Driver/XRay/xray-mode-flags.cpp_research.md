# Research: sources/llvm-project/clang/test/Driver/XRay/xray-mode-flags.cpp

Source group: `group-005803-e46718fd265c`
Grouped report: `Docs/researches/groups/group-005803-e46718fd265c_research.md`

## `sources/llvm-project/clang/test/Driver/XRay/xray-mode-flags.cpp`
Purpose: validates XRay runtime mode selection and additive override rules. Important symbols/config are `-fxray-modes=xray-fdr|xray-basic|all|none`, target-dependent defaults, and expected runtime library names. Risk/study: this is the main spec for user-facing XRay mode composition at driver level.
