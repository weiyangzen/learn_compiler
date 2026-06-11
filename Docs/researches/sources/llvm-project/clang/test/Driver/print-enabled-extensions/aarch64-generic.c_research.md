# Research: sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-generic.c

Source group: `group-005816-d35b50dc7e3a`
Grouped report: `Docs/researches/groups/group-005816-d35b50dc7e3a_research.md`

## `sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-generic.c`
Purpose: sanity test for `-mcpu=generic`. Only `FEAT_AdvSIMD`, `FEAT_ETE`, `FEAT_FP`, and `FEAT_TRBE` are expected, making this the conservative default-driver profile in the prompt. Integration role: checks the non-specific AArch64 default path rather than a named CPU or architecture revision. Risk/study: the inclusion of `ETE`/`TRBE` is notable and worth remembering when interpreting “generic.”
