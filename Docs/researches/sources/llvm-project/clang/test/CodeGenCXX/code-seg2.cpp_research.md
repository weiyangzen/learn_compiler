# Research: sources/llvm-project/clang/test/CodeGenCXX/code-seg2.cpp

Source group: `group-005783-a6722e084f10`
Grouped report: `Docs/researches/groups/group-005783-a6722e084f10_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/code-seg2.cpp`
Template-focused `code_seg` test covering class template members, out-of-line member definitions under changing pragmas, explicit specializations, primary function templates, and explicit specializations that must not inherit the primary’s segment. Key symbols are `ClassOne`, `ClassTwo`, `bar66`, and their callers; integration risk is segment selection at instantiation/specialization time.
