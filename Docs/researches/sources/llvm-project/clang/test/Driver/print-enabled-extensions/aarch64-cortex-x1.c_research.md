# Research: sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-cortex-x1.c

Source group: `group-005816-d35b50dc7e3a`
Grouped report: `Docs/researches/groups/group-005816-d35b50dc7e3a_research.md`

## `sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-cortex-x1.c`
Purpose: performance-core test for `-mcpu=cortex-x1`. The expected set is older high-end Armv8.x: crypto, DPB, DotProd, FP16, LOR/LRCPC/LSE, PMUv3, RAS/RDM, `SPE`, `SSBS`, UAO, and VHE, but without the broader v9-era BF16/BTI/MTE/SVE2 stack. Integration role: anchors the X-line before the Armv9 transition. Risk/study: compare against `x1c` and `x2`.
