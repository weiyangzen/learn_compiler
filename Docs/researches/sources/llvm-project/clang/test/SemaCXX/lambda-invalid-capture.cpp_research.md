# Research: sources/llvm-project/clang/test/SemaCXX/lambda-invalid-capture.cpp

Source group: `group-006073-b0c1ccc398ae`
Grouped report: `Docs/researches/groups/group-006073-b0c1ccc398ae_research.md`

## `sources/llvm-project/clang/test/SemaCXX/lambda-invalid-capture.cpp`
Purpose: crash-regression for capturing objects of invalid type and for implicit capture failure inside a lambda with no default capture. Symbols/config: invalid `struct g { j; }`, capture of `child` and `child[100]`, and `pr43080` using `i` in `sizeof i < i`. Dependencies/integration: parser/Sema recovery around invalid captured entities. Risks/study: the captures are used to ensure closure formation still behaves predictably even when the captured declaration itself is broken.
