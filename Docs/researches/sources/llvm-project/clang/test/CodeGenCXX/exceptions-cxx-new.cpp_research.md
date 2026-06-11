# Research: sources/llvm-project/clang/test/CodeGenCXX/exceptions-cxx-new.cpp

Source group: `group-005786-b89c537bfddc`
Grouped report: `Docs/researches/groups/group-005786-b89c537bfddc_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/exceptions-cxx-new.cpp`

- Purpose: validates MSVC C++ EH IR using funclets for catches and cleanups.
- Important symbols/config: `test_catch()` with typed catches, `Cleanup` dtor that itself calls `f(-1)`, and `test_cleanup()`.
- Dependencies/integration: exercises `catchswitch`, `catchpad`, `catchret`, `cleanuppad`, cleanup unwind-to-caller, and terminate-on-throwing-destructor behavior.
- Risks/study notes: good reference for Windows funclet IR shape. The destructor definition is especially important because it shows terminate handling inside a destructor’s own unwind path.
