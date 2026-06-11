# Research: sources/llvm-project/clang/test/Driver/ps4-ps5-header-search.c

Source group: `group-005817-92a09475cf86`
Grouped report: `Docs/researches/groups/group-005817-92a09475cf86_research.md`

## `sources/llvm-project/clang/test/Driver/ps4-ps5-header-search.c`
Purpose: tests PS4/PS5 SDK header search layout from environment and `-isysroot`. Important configuration is use of `SCE_ORBIS_SDK_DIR` / `SCE_PROSPERO_SDK_DIR`, expectation of `target/include` and `target/include_common`, and negative check for `/usr/include`. Integration role: regression coverage for console SDK header isolation. Risk/study note: path layout assumptions are explicit and platform-specific.
