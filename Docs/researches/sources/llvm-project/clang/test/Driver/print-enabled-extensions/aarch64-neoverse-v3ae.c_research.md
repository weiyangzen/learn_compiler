# Research: sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-neoverse-v3ae.c

Source group: `group-005817-92a09475cf86`
Grouped report: `Docs/researches/groups/group-005817-92a09475cf86_research.md`

## `sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-neoverse-v3ae.c`
Purpose: same driver surface as `neoverse-v3`, but for the `neoverse-v3ae` CPU alias/preset. The checked feature list is effectively the same rich set as v3, so this test primarily validates the distinct CPU spelling maps to the intended extension bundle. Integration role: alias-specific regression coverage in the CPU database. Risk/study note: if AE diverges semantically later, this copy must evolve separately or it will mask intended differences.
