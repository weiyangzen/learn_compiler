# Research: sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-c1-ultra.c

Source group: `group-005816-d35b50dc7e3a`
Grouped report: `Docs/researches/groups/group-005816-d35b50dc7e3a_research.md`

## `sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-c1-ultra.c`
Purpose: CPU mapping golden file for `-mcpu=c1-ultra`. Visible expectations are again the premium/pro-style server feature set with `SPE`, `SME/SME2`, `MTE`, `LRCPC3`, `SVE2`, and `SPECRES2`; dependencies are the standard lit/FileCheck harness. Integration role: confirms this model name is accepted and prints the same current extension table. Risk/study: if the implementation later differentiates ultra from pro/premium, this file will need explicit delta coverage.
