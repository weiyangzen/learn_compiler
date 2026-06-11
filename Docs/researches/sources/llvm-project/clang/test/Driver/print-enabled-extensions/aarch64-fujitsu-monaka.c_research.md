# Research: sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-fujitsu-monaka.c

Source group: `group-005816-d35b50dc7e3a`
Grouped report: `Docs/researches/groups/group-005816-d35b50dc7e3a_research.md`

## `sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-fujitsu-monaka.c`
Purpose: richest CPU mapping test in this subset, for `-mcpu=fujitsu-monaka`. Important symbols include rare or high-end features such as `FP8`, `FP8DOT2`, `FP8DOT4`, `FP8FMA`, `LS64/LS64_V/LS64_ACCDATA`, `LUT`, `MEC`, `RME`, `RNG`, `SHA3/SHA512`, `SM3/SM4`, and SVE crypto extensions, on top of a very broad modern baseline. Integration role: stress-tests the feature printer against a large vendor-specific superset. Risk/study: extremely brittle to table changes, but excellent for learning uncommon `FEAT_*` names supported by the driver.
