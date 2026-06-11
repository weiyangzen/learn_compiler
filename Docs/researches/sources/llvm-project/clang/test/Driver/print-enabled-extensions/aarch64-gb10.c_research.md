# Research: sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-gb10.c

Source group: `group-005816-d35b50dc7e3a`
Grouped report: `Docs/researches/groups/group-005816-d35b50dc7e3a_research.md`

## `sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-gb10.c`
Purpose: high-end vendor CPU test for `-mcpu=gb10`. The profile is broad and modern, with AMU, BF16, BTI, ECV/FGT/HCX, MTE, SVE2, SHA3/SHA512, SM3/SM4, SVE crypto extensions, `SPEv1p2`, `WFxT`, and `XS`, but it lacks the Monaka-only FP8/LS64/LUT/MEC/RME items visible above. Integration role: validates a large but distinct vendor feature superset. Risk/study: best studied as “Monaka minus a few bleeding-edge features.”
