# Research: sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-cortex-a78.c

Source group: `group-005816-d35b50dc7e3a`
Grouped report: `Docs/researches/groups/group-005816-d35b50dc7e3a_research.md`

## `sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-cortex-a78.c`
Purpose: CPU mapping test for `-mcpu=cortex-a78`. The visible delta over `a77` is `FEAT_SPE`, while the rest of the feature set remains in the same Armv8.x family with crypto, FP16, DPB, DotProd, RAS, `SSBS`, UAO, and VHE. Integration role: guards the introduction of profiling support for this core. Risk/study: good comparison file for `a78ae` and `x1`.
