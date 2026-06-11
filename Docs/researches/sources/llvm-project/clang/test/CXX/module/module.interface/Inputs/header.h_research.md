# Research: sources/llvm-project/clang/test/CXX/module/module.interface/Inputs/header.h

Source group: `group-005097-a82a4b4e9050`
Grouped report: `Docs/researches/groups/group-005097-a82a4b4e9050_research.md`

## `sources/llvm-project/clang/test/CXX/module/module.interface/Inputs/header.h`
Purpose: helper header for header-unit/textual-import tests; it declares `foo`, `bar::baz()`, and a `static int baz`. Integration role is to provide names with different visibility/linkage shapes. Study note: the `static` variable matters for module visibility tests.
