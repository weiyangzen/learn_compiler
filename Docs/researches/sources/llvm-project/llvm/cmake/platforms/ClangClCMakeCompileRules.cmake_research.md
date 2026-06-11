# Research: sources/llvm-project/llvm/cmake/platforms/ClangClCMakeCompileRules.cmake

Source group: `group-006143-fb7452915471`
Grouped report: `Docs/researches/groups/group-006143-fb7452915471_research.md`

## `sources/llvm-project/llvm/cmake/platforms/ClangClCMakeCompileRules.cmake`
Purpose: patch CMake compile command templates so `clang-cl` treats `/Users/...` source paths as paths, not `/U` undefines. Important configuration: string-replaces `-c <SOURCE>` with `-c -- <SOURCE>` in `CMAKE_C_COMPILE_OBJECT` and `CMAKE_CXX_COMPILE_OBJECT`. Dependencies: CMake’s rule-variable format and `clang-cl` argument parsing. Integration role: included as `CMAKE_USER_MAKE_RULES_OVERRIDE` from Windows cross-toolchain setups on macOS. Risks: narrow textual replacement assumes CMake’s default rule shape. Study notes: tiny fix, but important for mixed Windows-target/macOS-host builds.
