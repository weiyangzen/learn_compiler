# Research: sources/llvm-project/clang/cmake/modules/AddClang.cmake

Source group: `group-004760-7a0e00415517`
Grouped report: `Docs/researches/groups/group-004760-7a0e00415517_research.md`

## `sources/llvm-project/clang/cmake/modules/AddClang.cmake`
Core Clang CMake helper module wrapping LLVM macros for tablegen, libraries, executables, tools, symlinks, and target linking. Important symbols are `clang_tablegen`, `add_clang_library`, `add_clang_tool`, `add_clang_symlink`, and `clang_target_link_libraries`; it handles IDE header grouping, object/static/shared mode selection, install/export registration, Windows resource metadata, and `clang-cpp`/`llvm-driver` special cases. Integration role is central build-system infrastructure; risks are macro-heavy control flow, global property mutation (`CLANG_EXPORTS`, `CLANG_STATIC_LIBS`, etc.), and behavior that changes significantly with `BUILD_SHARED_LIBS`, `LLVM_INSTALL_TOOLCHAIN_ONLY`, and driver/dylib toggles.
