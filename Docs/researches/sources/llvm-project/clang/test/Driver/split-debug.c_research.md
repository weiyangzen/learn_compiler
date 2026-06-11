# Research: sources/llvm-project/clang/test/Driver/split-debug.c

Source group: `group-005819-7170f58a472f`
Grouped report: `Docs/researches/groups/group-005819-7170f58a472f_research.md`

## `sources/llvm-project/clang/test/Driver/split-debug.c`
Purpose: detailed regression suite for `-gsplit-dwarf` and `-gsplit-dwarf=single|split`, including interactions with `-g*`, `-dumpdir`, non-ELF targets, objcopy extraction, LTO-backend IR input, and `-fsplit-dwarf-inlining`. Important outputs are `-split-dwarf-file`, `-split-dwarf-output`, `-ggnu-pubnames`, `objcopy --extract-dwo/--strip-dwo`, and suppression on Darwin or `-g0`; integration role is debug-fission job construction. Risk: many mode interactions and filename-derivation rules make this area regression-prone.
