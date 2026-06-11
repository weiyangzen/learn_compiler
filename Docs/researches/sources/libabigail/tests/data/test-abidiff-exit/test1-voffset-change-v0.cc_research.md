# Research: sources/libabigail/tests/data/test-abidiff-exit/test1-voffset-change-v0.cc

Source group: `group-004743-f44c3d40f8ee`
Grouped report: `Docs/researches/groups/group-004743-f44c3d40f8ee_research.md`

## `sources/libabigail/tests/data/test-abidiff-exit/test1-voffset-change-v0.cc`
Purpose: baseline vtable-order test; comments show it is meant to be compiled with debug info into an object file. Class `C` declares `virtual int virtual_func0();` then `virtual char virtual_func1();`, and both out-of-line definitions are provided to force emission. Dependencies are C++ virtual dispatch layout rules, especially slot order by declaration order. Study note: no data members are present, so the interesting ABI surface is purely the virtual function ordering.
