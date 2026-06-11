# Research: sources/llvm-project/clang/test/CodeGenCXX/visibility-inlines-hidden-static-local-var.cpp

Source group: `group-005796-cf5e6752faae`
Grouped report: `Docs/researches/groups/group-005796-cf5e6752faae_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/visibility-inlines-hidden-static-local-var.cpp`
This file checks the newer `-fvisibility-inlines-hidden-static-local-var` behavior: static locals inside inline functions/methods can be forced hidden independently of non-inline locals. `f1`, `f2`, `S::f3`, `f4`-`f7`, and `S2::f8` separate inline vs non-inline and default-visible vs class-visible cases. Risk is accidentally applying function visibility rules to storage duration entities too broadly.
