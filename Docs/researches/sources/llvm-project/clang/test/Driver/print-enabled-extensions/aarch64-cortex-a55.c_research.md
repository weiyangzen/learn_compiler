# Research: sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-cortex-a55.c

Source group: `group-005816-d35b50dc7e3a`
Grouped report: `Docs/researches/groups/group-005816-d35b50dc7e3a_research.md`

## `sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-cortex-a55.c`
Purpose: medium-generation little-core test for `-mcpu=cortex-a55`. The expected set adds DPB, DotProd, FP16, LOR/LRCPC/LSE, PAN/PAN2, RAS/RDM, UAO, and VHE on top of the crypto/FP baseline. Integration role: captures the shift from simple Armv8.0-era cores to feature-richer Armv8.2/8.4 profiles. Risk/study: direct precursor for later A65/A75-style files.
