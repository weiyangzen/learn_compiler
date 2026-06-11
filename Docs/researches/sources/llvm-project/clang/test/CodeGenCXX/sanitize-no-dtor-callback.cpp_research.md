# Research: sources/llvm-project/clang/test/CodeGenCXX/sanitize-no-dtor-callback.cpp

Source group: `group-005794-ac6c95118eb8`
Grouped report: `Docs/researches/groups/group-005794-ac6c95118eb8_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/sanitize-no-dtor-callback.cpp`
Negative counterpart to the sanitizer dtor tests: with `-fno-sanitize-memory-use-after-dtor`, destructors should still exist but contain no sanitizer callback insertion. Its role is policy enforcement for the opt-out flag.
