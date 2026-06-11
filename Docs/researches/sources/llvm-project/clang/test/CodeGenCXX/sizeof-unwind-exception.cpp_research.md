# Research: sources/llvm-project/clang/test/CodeGenCXX/sizeof-unwind-exception.cpp

Source group: `group-005794-ac6c95118eb8`
Grouped report: `Docs/researches/groups/group-005794-ac6c95118eb8_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/sizeof-unwind-exception.cpp`
Exception ABI test ensuring the catch-object address is computed from `__cxa_begin_catch` with the correct platform-specific `UnwindException` size offset. The main study note is that the same source yields different GEP offsets and even calling convention differences on MinGW ARM.
