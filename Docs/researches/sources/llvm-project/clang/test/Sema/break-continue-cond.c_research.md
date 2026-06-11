# Research: sources/llvm-project/clang/test/Sema/break-continue-cond.c

Source group: `group-006050-66f91380c3d0`
Grouped report: `Docs/researches/groups/group-006050-66f91380c3d0_research.md`

## `sources/llvm-project/clang/test/Sema/break-continue-cond.c`
Purpose: verifies `break`/`continue` inside GNU statement expressions used in loop/switch headers obey the surrounding control-flow rules. Functions `err`, `in_outer_loop`, and `in_outer_switch` compare illegal top-level uses against cases nested inside an enclosing loop or switch, with extra C++ range-for coverage. Integration role: protects parser/Sema interaction for statement expressions in condition/init/increment positions.
