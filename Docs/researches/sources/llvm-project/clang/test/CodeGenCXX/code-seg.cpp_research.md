# Research: sources/llvm-project/clang/test/CodeGenCXX/code-seg.cpp

Source group: `group-005783-a6722e084f10`
Grouped report: `Docs/researches/groups/group-005783-a6722e084f10_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/code-seg.cpp`
Windows/MSVC-style `__declspec(code_seg)` plus `#pragma code_seg` precedence test for free functions, member functions, nested classes, virtuals, and compiler-generated copy constructors. Key symbols are `bar_one`, `Foo*`, `FooThree`, `FooFour`, `FooFive`, `FooSix`, and the synthesized copy ctors; the main study note is that this codifies Clang’s intended compatibility with documented and observed MSVC quirks.
