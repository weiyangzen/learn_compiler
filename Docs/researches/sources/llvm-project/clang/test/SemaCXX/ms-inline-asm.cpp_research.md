# Research: sources/llvm-project/clang/test/SemaCXX/ms-inline-asm.cpp

Source group: `group-006074-511779539651`
Grouped report: `Docs/researches/groups/group-006074-511779539651_research.md`

## `sources/llvm-project/clang/test/SemaCXX/ms-inline-asm.cpp`
- `Purpose / integration`: Tests field/enum lookup inside MS-style inline asm blocks.
- `Key points`: Assembly references like `asdf::a_global.a3.b2`, `A::B::kValue`, and anonymous-struct `indirect_field` must resolve; invalid field references currently produce rough “undeclared label” diagnostics. Study note: this exercises the asm parser’s C++ name lookup bridge.
