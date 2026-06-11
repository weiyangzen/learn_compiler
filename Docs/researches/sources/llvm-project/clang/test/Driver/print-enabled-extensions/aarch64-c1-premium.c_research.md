# Research: sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-c1-premium.c

Source group: `group-005816-d35b50dc7e3a`
Grouped report: `Docs/researches/groups/group-005816-d35b50dc7e3a_research.md`

## `sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-c1-premium.c`
Purpose: driver golden file for `-mcpu=c1-premium`. Compared with `c1-nano`, the visible addition is profiling support via `FEAT_SPE` and `FEAT_SPEv1p2`, while the rest of the broad SME/SVE/MTE-heavy set stays similar. Integration role: ensures premium SKU naming resolves to the intended feature superset. Risk/study: currently very close to `c1-pro` and `c1-ultra`, so differences must be intentional and small.
