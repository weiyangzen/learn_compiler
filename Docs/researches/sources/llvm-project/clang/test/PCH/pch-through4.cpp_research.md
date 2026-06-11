# Research: sources/llvm-project/clang/test/PCH/pch-through4.cpp

Source group: `group-006019-712e0a0755ad`
Grouped report: `Docs/researches/groups/group-006019-712e0a0755ad_research.md`

## `sources/llvm-project/clang/test/PCH/pch-through4.cpp`
Purpose: hdrstop/PCH regression involving macros that expand in a function prototype. `#pragma once`, inclusion of `pch-through-macro.h`, and declaration `void f(InOut(a) char *b, unsigned long a);` ensure macro-expanded annotations survive the partial-PCH boundary. Risk is macro token capture around hdrstop.
