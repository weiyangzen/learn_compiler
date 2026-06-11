# Research: sources/llvm-project/clang/test/ExtractAPI/multiple_inheritance.cpp

Source group: `group-005821-fe87a50a23da`
Grouped report: `Docs/researches/groups/group-005821-fe87a50a23da_research.md`

## `sources/llvm-project/clang/test/ExtractAPI/multiple_inheritance.cpp`
Verifies multiple inheritance relationship emission. Symbols are `Fizz`, `Foo`, `Bar`, `FooBar`, with `inheritsFrom` edges `Foo->Fizz`, `Bar->Fizz`, and `FooBar` inheriting from both `Foo` and `Bar`; declaration fragments intentionally summarize declarations without bases. Study note: relationship edges, not declaration text, carry inheritance topology.
