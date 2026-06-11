# Research: sources/llvm-project/clang/test/CoverageMapping/nestedclass.cpp

Source group: `group-005800-ba74eadfb13d`
Grouped report: `Docs/researches/groups/group-005800-ba74eadfb13d_research.md`

## `sources/llvm-project/clang/test/CoverageMapping/nestedclass.cpp`
Purpose: ensures nested and doubly nested class methods each get proper file regions in coverage mapping. Key symbols are `Test::emitTest`, `Test2::emitTest2`, `Test3::emitTest3`; integration is with method emission across nested type scopes. Risk is low semantically; the test mostly guards symbol-to-region association and indentation/line tracking.
