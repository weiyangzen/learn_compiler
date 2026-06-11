# Research: sources/llvm-project/clang/test/Driver/fforce-dwarf-frame.c

Source group: `group-005809-9339364a6619`
Grouped report: `Docs/researches/groups/group-005809-9339364a6619_research.md`

## `sources/llvm-project/clang/test/Driver/fforce-dwarf-frame.c`
Minimal driver propagation test for `-fforce-dwarf-frame` and its negation on ARM. It checks only presence/absence in the `-###` cc1 line, so its integration role is guarding boolean flag forwarding; risk is low coverage because it does not exercise downstream DWARF emission.
