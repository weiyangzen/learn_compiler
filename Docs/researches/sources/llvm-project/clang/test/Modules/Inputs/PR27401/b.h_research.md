# Research: sources/llvm-project/clang/test/Modules/Inputs/PR27401/b.h

Source group: `group-005837-b2d8e800bf38`
Grouped report: `Docs/researches/groups/group-005837-b2d8e800bf38_research.md`

## `sources/llvm-project/clang/test/Modules/Inputs/PR27401/b.h`
Includes `a.h` and defines `__vector_base`/`vector` using those traits in noexcept specifications; `GetUniquePtrType` instantiates `vector<char>`. Role is template/noexcept merge regression. Risk/study: default allocator template arg matters.
