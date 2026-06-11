# Research: sources/llvm-project/clang/tools/libclang/CMakeLists.txt

Source group: `group-006101-e88a69d3b973`
Grouped report: `Docs/researches/groups/group-006101-e88a69d3b973_research.md`

## `sources/llvm-project/clang/tools/libclang/CMakeLists.txt`
- Purpose: builds `libclang` shared/static variants, enumerates source/header inputs, wires platform-specific export/version-script behavior, and installs headers/python bindings.
- Important configuration: `LIBCLANG_SOVERSION_ARG`, `SOURCES`, `LIBS`, `LIBCLANG_BUILD_STATIC`, `LLVM_EXPORTED_SYMBOL_FILE`, `USE_VERSION_SCRIPT`, `ENABLE_SHARED`, `ENABLE_STATIC`, `output_name`.
- Dependencies: many Clang libraries (`clangAST`, `clangFrontend`, `clangSema`, `clangUnifiedSymbolResolution`, etc.), optional `dl`, Python for export-list generation, linker version-script support.
- Integration role: this is the ABI/build contract for libclang; it controls symbol exports, output naming (`clang` vs `libclang`), header installation, and whether static/shared variants coexist.
- Risks: ABI/versioning is intentionally delicate; comments note historical inconsistency around `LIBCLANG_SOVERSION` vs `LIBCLANG_LIBRARY_VERSION`; platform-specific export handling can easily break downstream loading/linking.
- Study notes: for ABI/binary-tooling work, this file and `libclang.map` are the first places to inspect together.
