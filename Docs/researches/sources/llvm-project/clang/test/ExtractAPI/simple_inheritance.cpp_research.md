# Research: sources/llvm-project/clang/test/ExtractAPI/simple_inheritance.cpp

Source group: `group-005821-fe87a50a23da`
Grouped report: `Docs/researches/groups/group-005821-fe87a50a23da_research.md`

## `sources/llvm-project/clang/test/ExtractAPI/simple_inheritance.cpp`
Minimal inheritance regression for one derived class. It checks two class symbols and one `inheritsFrom` edge `Bar -> Foo`, with no extra relationship noise. Study note: this is the base comparison point for the multiple-inheritance variant.
