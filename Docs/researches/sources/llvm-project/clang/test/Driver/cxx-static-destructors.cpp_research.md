# Research: sources/llvm-project/clang/test/Driver/cxx-static-destructors.cpp

Source group: `group-005807-45a488f6b128`
Grouped report: `Docs/researches/groups/group-005807-45a488f6b128_research.md`

## `sources/llvm-project/clang/test/Driver/cxx-static-destructors.cpp`
- Purpose: verifies lowering of `-fc++-static-destructors` modes.
- Important config: modes `all`, `none`, `thread-local`, shorthand positive flag, and `-fno-c++-static-destructors`.
- Integration role: C++ codegen-policy option passthrough.
- Risk/study note: concise reference for accepted spellings and cancellation behavior.
