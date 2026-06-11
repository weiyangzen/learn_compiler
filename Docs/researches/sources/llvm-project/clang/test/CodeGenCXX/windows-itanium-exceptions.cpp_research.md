# Research: sources/llvm-project/clang/test/CodeGenCXX/windows-itanium-exceptions.cpp

Source group: `group-005797-331e8e652085`
Grouped report: `Docs/researches/groups/group-005797-331e8e652085_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/windows-itanium-exceptions.cpp`
Purpose: verify C++ exception codegen on Windows Itanium targets using `__cxa_*` personality/runtime rather than MSVC EH. Important symbols are `except`, `attempt`, external `_ZTIi`, and the checked `landingpad`/`__cxa_begin_catch`/`__cxa_end_catch` sequence. Dependencies are Windows Itanium ABI, not MSVC ABI, plus assertions-enabled builds. Study note: this file is a concise proof that Windows Itanium follows the GNU-style C++ EH runtime model.
