# Research: sources/llvm-project/clang/test/Driver/print-supported-extensions-aarch64.c

Source group: `group-005817-92a09475cf86`
Grouped report: `Docs/researches/groups/group-005817-92a09475cf86_research.md`

## `sources/llvm-project/clang/test/Driver/print-supported-extensions-aarch64.c`
Purpose: exhaustive-ish test for `--print-supported-extensions` on AArch64. Important symbols are the printed extension names, associated `FEAT_*` mappings, shorthand rows like `sve2-aes`, and very new architectural items (`cmpbr`, `cpa`, `gcs`, `lse128`, `sme2p3`, `sve2p3`, etc.); strict whitespace and implicit negative checks enforce format stability. Integration role: primary regression surface for the public AArch64 extension catalog exposed by the driver. Risk/study note: this is highly volatile because it tracks the evolving architecture taxonomy.
