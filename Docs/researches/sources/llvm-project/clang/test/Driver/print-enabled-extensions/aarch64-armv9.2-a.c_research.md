# Research: sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-armv9.2-a.c

Source group: `group-005816-d35b50dc7e3a`
Grouped report: `Docs/researches/groups/group-005816-d35b50dc7e3a_research.md`

## `sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-armv9.2-a.c`
Purpose: golden driver test for `--print-enabled-extensions` on `-march=armv9.2-a`. Important config is `REQUIRES: aarch64-registered-target` plus `FileCheck --strict-whitespace --implicit-check-not=FEAT_`; the expected set is a broad architectural baseline with AMU, BTI, BF16, RME, SVE/SVE2, virtualization, tracing, and speculation controls. Integration role: verifies architecture-name to feature-set expansion, not codegen. Risk/study: brittle to feature ordering and description text; useful baseline for later `armv9.x` deltas.
