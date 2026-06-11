# Research: sources/libabigail/tests/data/test-abidiff-exit/test1-voffset-change-v1.cc

Source group: `group-004743-f44c3d40f8ee`
Grouped report: `Docs/researches/groups/group-004743-f44c3d40f8ee_research.md`

## `sources/libabigail/tests/data/test-abidiff-exit/test1-voffset-change-v1.cc`
Purpose: changed vtable-order fixture where the declaration order is reversed: `virtual_func1` precedes `virtual_func0`. Implementations remain the same, so the intended delta is vtable slot/voffset movement rather than symbol addition or removal. Integration role is to validate that abidiff catches virtual offset changes induced solely by declaration reordering. Risk/study note: this depends on compiler ABI conventions that preserve declaration-order slot assignment.
