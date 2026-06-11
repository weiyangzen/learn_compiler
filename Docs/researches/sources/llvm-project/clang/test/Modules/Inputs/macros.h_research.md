# Research: sources/llvm-project/clang/test/Modules/Inputs/macros.h

Source group: `group-005837-b2d8e800bf38`
Grouped report: `Docs/researches/groups/group-005837-b2d8e800bf38_research.md`

## `sources/llvm-project/clang/test/Modules/Inputs/macros.h`
Defines/exports/private-marks macros `MODULE`, `INTEGER`, `FLOAT`, checks `__building_module(macros)`, includes `macros-indirect.h`, and declares `int (INTEGER);`. Role is central macro import/export visibility fixture. Risk/study: `#__public_macro`/`#__private_macro` behavior is the subject.
