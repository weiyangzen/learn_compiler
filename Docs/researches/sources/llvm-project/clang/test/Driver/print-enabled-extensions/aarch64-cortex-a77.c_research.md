# Research: sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-cortex-a77.c

Source group: `group-005816-d35b50dc7e3a`
Grouped report: `Docs/researches/groups/group-005816-d35b50dc7e3a_research.md`

## `sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-cortex-a77.c`
Purpose: CPU-name test for `-mcpu=cortex-a77`. The expected set mirrors `a76` in this prompt, including DPB, DotProd, FP16, LRCPC/LSE, RAS/RDM, `SSBS`, UAO, and VHE. Integration role: protects the mapping for a later big-core generation without assuming newer v9 features. Risk/study: useful as a pre-`a78`/`x1` comparison point.
