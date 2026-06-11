# Research: sources/llvm-project/clang/test/Index/get-cursor.cpp

Source group: `group-005830-76f4619c8f1c`
Grouped report: `Docs/researches/groups/group-005830-76f4619c8f1c_research.md`

## `sources/llvm-project/clang/test/Index/get-cursor.cpp`
Broad C++ cursor/completion/spelling regression matrix. It covers overloaded constructors in `X`, implicit member refs in `Y`/`YDerived`, local classes, template non-type function-pointer parameters (`TS`), explicit specialization (`TC<char>`), a large operator surface in `A`, range-for, user-defined literals, several `noexcept` spellings, and in-class enum initialization. Integration role is dense `c-index-test -cursor-at` coverage plus completion strings, USRs, template specialization metadata, and operator spelling classification; the main risk is extreme line/column sensitivity.
