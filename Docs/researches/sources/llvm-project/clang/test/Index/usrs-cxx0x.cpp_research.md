# Research: sources/llvm-project/clang/test/Index/usrs-cxx0x.cpp

Source group: `group-005832-0e8a67dcc5e5`
Grouped report: `Docs/researches/groups/group-005832-0e8a67dcc5e5_research.md`

## `sources/llvm-project/clang/test/Index/usrs-cxx0x.cpp`
Purpose: verify USR generation for C++11-specific language features. Key symbols are variadic template `tuple`, function `f(tuple<int,float,double>)`, and `TestCls::meth` overloads distinguished by ref-qualifiers `&`, `&&`, and rvalue-reference parameter `int&&`; `CHECK` asserts the resulting USR encodings. Study note: concise reference for how USRs encode variadics, ref qualifiers, and rvalue refs.
