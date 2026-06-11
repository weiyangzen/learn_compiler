# Research: sources/llvm-project/clang/test/Driver/aarch64-pauth-lr.c

Source group: `group-005803-e46718fd265c`
Grouped report: `Docs/researches/groups/group-005803-e46718fd265c_research.md`

## `sources/llvm-project/clang/test/Driver/aarch64-pauth-lr.c`
Purpose: checks `-mbranch-protection=pac-ret+pc...` variants map to return-address signing options plus `-mbranch-protection-pauth-lr`, with optional BTI and B-key selection. Risk/study: security-option lowering test specific to LR-authenticated PAC mode.
