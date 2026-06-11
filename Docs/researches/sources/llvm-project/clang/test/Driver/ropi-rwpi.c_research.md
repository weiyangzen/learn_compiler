# Research: sources/llvm-project/clang/test/Driver/ropi-rwpi.c

Source group: `group-005818-abe4ab909814`
Grouped report: `Docs/researches/groups/group-005818-abe4ab909814_research.md`

## `sources/llvm-project/clang/test/Driver/ropi-rwpi.c`
- Purpose: tests ARM embedded relocation-model flags `-fropi` and `-frwpi`.
- Important configuration: verifies mapping to `static`, `ropi`, `rwpi`, `ropi-rwpi`; rejects non-ARM targets, PIC/PIE combinations, C++ with ROPI unless `-fallow-unsupported`, and CMSE incompatibilities unless overridden.
- Dependencies: `FileCheck` on `-###` output and diagnostics.
- Integration role: documents driver gating for embedded position-independence modes that affect code/data addressing ABI.
- Risks: several incompatible-flag matrices here are policy-heavy and easy to disturb.
- Study note: notable distinction that RWPI is tolerated for C++ in cases where ROPI is not.
