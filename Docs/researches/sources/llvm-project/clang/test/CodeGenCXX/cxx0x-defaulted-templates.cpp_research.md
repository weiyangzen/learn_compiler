# Research: sources/llvm-project/clang/test/CodeGenCXX/cxx0x-defaulted-templates.cpp

Source group: `group-005783-a6722e084f10`
Grouped report: `Docs/researches/groups/group-005783-a6722e084f10_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/cxx0x-defaulted-templates.cpp`
Defaulted constructor emission test for explicit specialization, out-of-line defaulted primary template definition, explicit instantiation, and a global instantiated object. Key symbols are `X<bool>::X()`, `X<T>::X()`, explicit `template X<int>::X()`, and `X<char> x`; the risk is wrong linkage strength for defaulted templated ctors.
