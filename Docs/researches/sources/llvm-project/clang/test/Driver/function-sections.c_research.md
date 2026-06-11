# Research: sources/llvm-project/clang/test/Driver/function-sections.c

Source group: `group-005810-c31c1f5104f5`
Grouped report: `Docs/researches/groups/group-005810-c31c1f5104f5_research.md`

## `sources/llvm-project/clang/test/Driver/function-sections.c`
Purpose: verifies toggles for `-ffunction-sections`, `-fdata-sections`, `-f(no-)unique-section-names`, and LTO plugin propagation of section settings. Important behavior is last-flag-wins and explicit plugin opts `-function-sections=1/0`, `-data-sections=1/0`. Integration role: bridges front-end section flags into both cc1 and linker-plugin state. Risk/study note: default plugin behavior is intentionally absence-based, so regressions may show up as unexpected extra opts.
