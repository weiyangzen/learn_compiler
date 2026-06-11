# Research: sources/llvm-project/clang/test/Driver/fpartition-static-data-sections.c

Source group: `group-005809-9339364a6619`
Grouped report: `Docs/researches/groups/group-005809-9339364a6619_research.md`

## `sources/llvm-project/clang/test/Driver/fpartition-static-data-sections.c`
Tests target gating and LTO-specific lowering for `-fpartition-static-data-sections`. Supported targets get both cc1 flag forwarding and `-mllvm -memprof-annotate-static-data-prefix`; LTO also gets `-plugin-opt=-partition-static-data-sections`, while ARM rejects the option; this integrates driver, LLVM backend toggles, and linker plugin options.
