# Research: sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-exynos-m4.c

Source group: `group-005816-d35b50dc7e3a`
Grouped report: `Docs/researches/groups/group-005816-d35b50dc7e3a_research.md`

## `sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-exynos-m4.c`
Purpose: vendor CPU test for `-mcpu=exynos-m4`. This profile steps up to DPB, DotProd, FP16, LOR, LSE, PAN/PAN2, RAS/RDM, UAO, and VHE, but notably does not show `LRCPC` in the visible list. Integration role: captures Samsung’s mid-generation feature mix. Risk/study: compare against `exynos-m5` to see that the visible output is currently identical.
