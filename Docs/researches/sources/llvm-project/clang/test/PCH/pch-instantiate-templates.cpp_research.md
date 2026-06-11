# Research: sources/llvm-project/clang/test/PCH/pch-instantiate-templates.cpp

Source group: `group-006019-712e0a0755ad`
Grouped report: `Docs/researches/groups/group-006019-712e0a0755ad_research.md`

## `sources/llvm-project/clang/test/PCH/pch-instantiate-templates.cpp`
Purpose: similar template-instantiation timing test, but with a bad return conversion inside `A<T>::foo()`. `bar(A<double>*)` forces `A<double>::foo`, and the expected error should appear either in the TU or during PCH build depending on `-fpch-instantiate-templates`. Risk is duplicate/missed instantiation diagnostics.
