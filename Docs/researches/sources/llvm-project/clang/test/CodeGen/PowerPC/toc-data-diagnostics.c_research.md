# Research: sources/llvm-project/clang/test/CodeGen/PowerPC/toc-data-diagnostics.c

Source group: `group-005175-abaca153d32b`
Grouped report: `Docs/researches/groups/group-005175-abaca153d32b_research.md`

## `sources/llvm-project/clang/test/CodeGen/PowerPC/toc-data-diagnostics.c`
Purpose: Negative/diagnostic coverage for `-mtocdata` in unsupported cases.

Important symbols/configuration: Cases include oversized objects (`a`, `b`, `d`), over-aligned (`c`), sectioned (`e`), TLS (`f`), incomplete externs (`g`, `h`), flexible array member (`t3`), aliased globals (`globalOneWithAlias`, `globalTwoWithAlias`), and local static `ll`.

Dependencies: Driver/frontend diagnostic emission under AIX/XCOFF.

Integration role: Ensures Clang warns and suppresses TOC tagging rather than misapplying it.

Risks: Diagnostics are user-facing API; text stability matters. Aliases and incomplete types are especially subtle eligibility exclusions.

Study notes: Final IR check confirms absence of any `"toc-data"` attribute anywhere, not just on the warned globals.
