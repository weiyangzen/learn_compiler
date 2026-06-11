# Research: sources/llvm-project/clang/test/CodeGenCXX/sanitize-dtor-zero-size-field.cpp

Source group: `group-005794-ac6c95118eb8`
Grouped report: `Docs/researches/groups/group-005794-ac6c95118eb8_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/sanitize-dtor-zero-size-field.cpp`
Detailed C++20 layout test for `[[no_unique_address]]` empty and non-trivial empty members mixed with trivial/non-trivial fields, checking how destructor poisoning ranges split around zero-size subobjects and destructor calls. The risk is subtle layout-dependent off-by-one or overlapping-range logic, so this is the most layout-sensitive MSan file in the set.
