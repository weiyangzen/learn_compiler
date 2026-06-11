# Research: sources/llvm-project/clang/test/CodeGenCXX/mangle-ms-vector-types.cpp

Source group: `group-005788-d39de060ea06`
Grouped report: `Docs/researches/groups/group-005788-d39de060ea06_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/mangle-ms-vector-types.cpp`
Purpose: MS ABI RTTI/mangling coverage for Intel vector builtins and Clang ext-vector types under exceptions. `thow` checks typeinfo helper names for `__m64`, `__m128*`, `__m256*`; `foo*`/`rfoo*` check parameter and return spellings; `foov8hi`, `foovi4b`, and `foovf3` cover Clang’s custom `__clang::__vector` path. Integration role: keeps function ABI and EH metadata consistent for vector extensions. Risk: builtin and custom vector types do not share exactly the same naming rules.
