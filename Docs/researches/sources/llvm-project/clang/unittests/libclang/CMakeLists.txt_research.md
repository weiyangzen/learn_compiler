# Research: sources/llvm-project/clang/unittests/libclang/CMakeLists.txt

Source group: `group-006132-abd5d79d45ac`
Grouped report: `Docs/researches/groups/group-006132-abd5d79d45ac_research.md`

## `sources/llvm-project/clang/unittests/libclang/CMakeLists.txt`
Purpose: defines the main `libclangTests` unit-test target and includes a subordinate crash-test directory.
Important configuration: `add_clang_unittest(libclangTests LibclangTest.cpp LINK_LIBS libclang)` links tests directly against the C API library.
Integration role: this is the top-level build entry for normal libclang unit tests, with crash-specific coverage split into `CrashTests`.
Study notes/risk: minimal file, but the split implies crash tests need isolated binary behavior that the normal unittest target does not provide.
