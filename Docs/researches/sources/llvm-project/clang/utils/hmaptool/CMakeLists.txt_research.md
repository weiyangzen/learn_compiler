# Research: sources/llvm-project/clang/utils/hmaptool/CMakeLists.txt

Source group: `group-006137-b3ecbf45afc8`
Grouped report: `Docs/researches/groups/group-006137-b3ecbf45afc8_research.md`

## `sources/llvm-project/clang/utils/hmaptool/CMakeLists.txt`
CMake install/build glue for the `hmaptool` utility. Key configuration is the `CLANG_INSTALL_HMAPTOOL` option, installation into `CLANG_TOOLS_INSTALL_DIR`, and creation of `hmaptool`/`install-hmaptool` targets; integration role is packaging. Study note: the `ALL` custom target depends on a file/program named `hmaptool`, so the actual producer is elsewhere.
