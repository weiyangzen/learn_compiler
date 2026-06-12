# Research: sources/llvm-project/clang-tools-extra/clang-tidy/CMakeLists.txt

## Purpose
This CMake file configures and builds the core `clangTidy` library, registers check module subdirectories, exports the module list, and installs public headers.

## Important APIs and Data Structures
It uses `configure_file`, `include_directories`, `add_clang_library`, conditional `clang_target_link_libraries`, many `add_subdirectory` calls, `ALL_CLANG_TIDY_CHECKS`, and optional install/custom-target rules.

## Control Flow
CMake generates `clang-tidy-config.h`, builds `clangTidy` from core sources, links Clang AST/matcher/analysis/basic/format/frontend/lex/rewrite/serialization/tooling libraries, conditionally links static analyzer libraries, adds all check-module directories, constructs `ALL_CLANG_TIDY_CHECKS`, conditionally appends custom/MPI modules, then adds plugin/tool/utils and header install targets.

## Dependencies
It depends on LLVM support/OpenMP components, generated driver options, static analyzer targets when enabled, and all listed clang-tidy module targets.

## Integration Points
This file is the top-level build aggregator for clang-tidy. The parent scope receives `ALL_CLANG_TIDY_CHECKS`, which downstream tool/plugin code can use for force-linking and registration.

## Risks
Adding a check module requires both a subdirectory and force-linker maintenance as noted in the comment. Conditional features must keep `ALL_CLANG_TIDY_CHECKS` consistent with enabled targets. Header installation is skipped when `LLVM_INSTALL_TOOLCHAIN_ONLY` is set.

## Test/Build Signals
Build signals include successful `clangTidy` library creation, all enabled module targets, plugin/tool/utils subtargets, and install target generation. Configuration tests should cover static analyzer and query-based custom check toggles.
