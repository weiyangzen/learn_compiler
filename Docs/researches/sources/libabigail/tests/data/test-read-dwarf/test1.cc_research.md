# Research: sources/libabigail/tests/data/test-read-dwarf/test1.cc

Source group: `group-004745-be6782a66018`
Grouped report: `Docs/researches/groups/group-004745-be6782a66018_research.md`

## `sources/libabigail/tests/data/test-read-dwarf/test1.cc`
Purpose: virtual-inheritance class-layout fixture. `struct s0 : virtual b0, virtual b1` defines nested typedefs, ctor/dtor, member function `mem_fun`, and external `foo(s0&)`; risk under test is correct DWARF modeling of virtual bases and member-function types.
