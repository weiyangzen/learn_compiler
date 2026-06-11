# Research: sources/llvm-project/clang/include/clang-c/CXCompilationDatabase.h

Source group: `group-004760-7a0e00415517`
Grouped report: `Docs/researches/groups/group-004760-7a0e00415517_research.md`

## `sources/llvm-project/clang/include/clang-c/CXCompilationDatabase.h`
Opaque C API for compile command databases (`compile_commands.json` style): create/dispose the database, query commands for one file or all files, inspect working directory/filename/args/mapped sources. Important ABI elements are `CXCompilationDatabase_Error` and the ownership rules for `CXCompilationDatabase`, `CXCompileCommands`, and `CXCompileCommand`. Integration role is tooling-facing access to build commands without the C++ API.
