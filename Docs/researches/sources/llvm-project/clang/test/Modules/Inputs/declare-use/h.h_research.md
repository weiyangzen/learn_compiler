# Research: sources/llvm-project/clang/test/Modules/Inputs/declare-use/h.h

Source group: `group-005837-b2d8e800bf38`
Grouped report: `Docs/researches/groups/group-005837-b2d8e800bf38_research.md`

## `sources/llvm-project/clang/test/Modules/Inputs/declare-use/h.h`
Includes `c.h`, problematic `d.h`, `h1.h`, and defines `h1 = aux_h*c*7*d;`; expected-error documents indirect-use violation. Role is negative direct-declare-use test.
