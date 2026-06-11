# Research: sources/libabigail/tests/data/test-alt-dwarf-file/test0-common.cc

Source group: `group-004744-a1788f320c42`
Grouped report: `Docs/researches/groups/group-004744-a1788f320c42_research.md`

## `sources/libabigail/tests/data/test-alt-dwarf-file/test0-common.cc`
Shared-library source for alternate DWARF/dwz testing. It defines `S::S()`, `S::get_m0()`, and `S::get_m1()` from `test0.h`; build comments show it must become `libtest0-common.so` and later participate in `dwz` common-debug generation. Integration role: split class implementation across DSOs so libabigail must follow externalized debug info.
