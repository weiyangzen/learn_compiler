# Research: sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-cortex-a65.c

Source group: `group-005816-d35b50dc7e3a`
Grouped report: `Docs/researches/groups/group-005816-d35b50dc7e3a_research.md`

## `sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-cortex-a65.c`
Purpose: CPU-name test for `-mcpu=cortex-a65`. It looks like the `a55`-class set plus speculation control via `FEAT_SSBS, FEAT_SSBS2`, while still carrying DPB, DotProd, FP16, LRCPC, LSE, PAN, RAS, UAO, and VHE. Integration role: catches the exact point where SSBS enters this lineage. Risk/study: compare to `a65ae` and `a75`.
