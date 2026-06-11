# Research: sources/llvm-project/clang/test/ExtractAPI/metadata_and_module.c

Source group: `group-005821-fe87a50a23da`
Grouped report: `Docs/researches/groups/group-005821-fe87a50a23da_research.md`

## `sources/llvm-project/clang/test/ExtractAPI/metadata_and_module.c`
Pure metadata smoke test for ExtractAPI output. `FileCheck` only asserts presence and structure of `metadata.formatVersion`, `metadata.generator`, and `module.platform` fields plus `--product-name=module`; there are no symbols. Study note: this is a contract guard for top-level JSON schema stability.
