# Research: sources/llvm-project/clang/test/CodeGen/no-devirt.cpp

Source group: `group-005772-78372921834f`
Grouped report: `Docs/researches/groups/group-005772-78372921834f_research.md`

## `sources/llvm-project/clang/test/CodeGen/no-devirt.cpp`
Purpose: ensures Clang does not devirtualize calls to template member functions in this setup, including PCH split cases.  
Important symbols/configuration: `TmplWithArray<T,N>`, virtual `operator[]`, `func1`, `func2`, `Wrapper::indexIt`, and the PCH permutations controlled by `TMPL_DEF_IN_HEADER` / `USEIT`.  
Dependencies/integration: crosses template instantiation, PCH serialization, and devirtualization heuristics.  
Risks/study notes: despite comments saying “Should devirtualize,” the `CHECK-DAG` expects calls to the member functions, so the regression target is “still emit calls” in these configurations.
