# Research: sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-c1-pro.c

Source group: `group-005816-d35b50dc7e3a`
Grouped report: `Docs/researches/groups/group-005816-d35b50dc7e3a_research.md`

## `sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-c1-pro.c`
Purpose: same class of CPU mapping test, for `-mcpu=c1-pro`. The checked output matches the premium-style set in this prompt, including `SPE`, `SPEv1p2`, `SME`, `SME2`, `LRCPC3`, and `SPECRES2`, so the file guards against accidental per-model drift. Integration role: regression coverage for CPU-name aliases/variants. Risk/study: visible duplication with sibling `c1-*` files suggests the primary value is name-to-table coverage.
