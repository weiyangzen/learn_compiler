# Research: sources/llvm-project/clang/test/CodeGenCXX/cxx-block-objects.cpp

Source group: `group-005783-a6722e084f10`
Grouped report: `Docs/researches/groups/group-005783-a6722e084f10_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/cxx-block-objects.cpp`
Checks that block copy/destroy helpers for captured C++ objects call `A`’s copy constructor and destructor. Key symbols are `A`, `main`, `__copy_helper_block_`, and `__destroy_helper_block_`; the risk is incorrect blocks runtime interop with nontrivial C++ object captures.
