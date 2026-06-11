# Research: sources/llvm-project/clang/test/DebugInfo/CXX/codeview-injected-class.cpp

Source group: `group-005800-ba74eadfb13d`
Grouped report: `Docs/researches/groups/group-005800-ba74eadfb13d_research.md`

## `sources/llvm-project/clang/test/DebugInfo/CXX/codeview-injected-class.cpp`
Purpose: regression that injected-class names from templates do not pollute nested type/member debug records in CodeView. Key symbols are `A`, nested templates `B`/`C`, specialization `C<B<FunctionIdT>>`, and `A::m_fn1`. Integration is nested-type record construction on Windows.
