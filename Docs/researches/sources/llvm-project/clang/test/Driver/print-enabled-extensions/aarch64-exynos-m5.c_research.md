# Research: sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-exynos-m5.c

Source group: `group-005816-d35b50dc7e3a`
Grouped report: `Docs/researches/groups/group-005816-d35b50dc7e3a_research.md`

## `sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-exynos-m5.c`
Purpose: vendor CPU mapping test for `-mcpu=exynos-m5`. The visible extension set matches `exynos-m4`, covering DPB, DotProd, FP16, LOR/LSE, PAN, RAS/RDM, UAO, and VHE on top of crypto/FP basics. Integration role: separate regression coverage for the CPU name even when the feature table is currently shared. Risk/study: duplicated output implies the lookup path, not the delta, is under test.
