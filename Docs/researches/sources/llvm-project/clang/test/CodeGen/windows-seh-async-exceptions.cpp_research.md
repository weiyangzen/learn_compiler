# Research: sources/llvm-project/clang/test/CodeGen/windows-seh-async-exceptions.cpp

Source group: `group-005777-dde1bc09357f`
Grouped report: `Docs/researches/groups/group-005777-dde1bc09357f_research.md`

## `sources/llvm-project/clang/test/CodeGen/windows-seh-async-exceptions.cpp`
Small async-exception regression ensuring a default-argument temporary with destructor does not incorrectly introduce SEH scope intrinsics around a simple call. `PrintfArg` and `devif_Warning` are the relevant symbols; integration role is avoiding over-eager cleanup funclets for ordinary calls.
