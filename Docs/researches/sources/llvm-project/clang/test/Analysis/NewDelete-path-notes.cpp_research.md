# Research: sources/llvm-project/clang/test/Analysis/NewDelete-path-notes.cpp

Source group: `group-005035-233998162bcf`
Grouped report: `Docs/researches/groups/group-005035-233998162bcf_research.md`

## `sources/llvm-project/clang/test/Analysis/NewDelete-path-notes.cpp`
Path-note test for `cplusplus.NewDelete` and `unix.Malloc`. It checks text/plist notes for a simple double delete and for `delete this` via `Odd::kill()`, verifying note sequencing like “Memory is allocated/released” and “Calling/Returning”. Integration role is diagnostic UX regression, not detection logic.
