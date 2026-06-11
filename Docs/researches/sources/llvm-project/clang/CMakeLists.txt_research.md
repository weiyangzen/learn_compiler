# Research: sources/llvm-project/clang/CMakeLists.txt

Source group: `group-004758-d525f6d257c1`
Grouped report: `Docs/researches/groups/group-004758-d525f6d257c1_research.md`

## `sources/llvm-project/clang/CMakeLists.txt`
Purpose: top-level Clang build configuration, covering standalone-vs-in-tree setup, toolchain discovery, optional feature toggles, install rules, test wiring, and bootstrap-stage orchestration.

- Important symbols/configuration: `CLANG_BUILT_STANDALONE`, `LLVM_INCLUDE_TESTS`, `CLANG_ENABLE_LIBXML2`, `CLANG_ENABLE_CIR`, `CLANG_DEFAULT_*` runtime/linker/sysroot settings, `CLANG_PLUGIN_SUPPORT`, `CLANG_INCLUDE_TESTS`, `CLANG_ENABLE_BOOTSTRAP`, and many cache variables passed through bootstrap stages.
- Dependencies: LLVM CMake modules (`AddLLVM`, `TableGen`, `HandleLLVMOptions`, etc.), Python3, optional LibXml2/Z3/Perl, platform-specific tools (`xcselect`, `llvm-ar`, `llvm-ranlib`, `lld`, `llvm-profdata`, etc.), and `ExternalProject` for bootstrap.
- Integration role: this is the build-system control plane for Clang itself, generating headers, wiring subdirectories (`lib`, `tools`, `runtime`, `test`, docs, examples), and shaping install/test/bootstrap behavior.
- Risks: large option surface means many cross-option fatal checks; bootstrap logic is complex and heavily platform-conditional; several deprecated or transitional knobs remain (`GCC_INSTALL_PREFIX`, `CLANG_FORCE_MATCHING_LIBCLANG_SOVERSION`).
- Study notes: the file has three big regimes worth separating mentally: standalone initialization, normal target/install/test setup, and optional multi-stage bootstrap via `ExternalProject_Add`.
