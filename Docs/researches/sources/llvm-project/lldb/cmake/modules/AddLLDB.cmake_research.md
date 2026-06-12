# Research: sources/llvm-project/lldb/cmake/modules/AddLLDB.cmake

## Purpose
Provides LLDB-specific CMake helper functions for tablegen, libraries, executables, tools, framework resource copying, Darwin post-install processing, rpath setup, Python module checks, debugserver discovery, and module-flag removal.

## Important APIs/Data Structures
- `lldb_tablegen` wraps LLVM TableGen and records LLDB tablegen/doc outputs.
- `add_lldb_library`, `add_lldb_executable`, `add_lldb_tool`, and `add_lldb_tool_subdirectory` wrap LLVM target creation with LLDB policies.
- `_lldb_links_liblldb_check` and `_lldb_propagate_links_liblldb` track transitive `liblldb` linkage.
- `lldb_check_header_layering` enforces module include/dependency rules.
- Framework/install helpers include `lldb_add_to_buildtree_lldb_framework` and `lldb_add_post_install_steps_darwin`.

## Control Flow
Consumers call these functions from LLDB subdirectories. Library creation parses flags, enforces internal/plugin dependency policies, calls `llvm_add_library`, links Clang libraries, sets install rules and folders, and propagates linkage metadata. Executable creation similarly wraps `add_llvm_executable`, handles Windows delay-load, install targets, and liblldb install dependencies.

## Dependencies
Depends on CMake GNU install dirs, LLVM CMake functions/macros such as `llvm_add_library`, `add_llvm_executable`, `add_llvm_install_targets`, `tablegen`, and platform tools such as `xcrun` for Darwin post-install steps.

## Integration Points
This module is included by top-level LLDB CMake and used throughout LLDB source/tool/plugin CMake files. It feeds global properties later consumed by binding install wiring and plugin layering checks.

## Risks
Layering checks scan source/header includes at configure time and can fail builds on new dependencies. Global properties must be set consistently or install dependencies for `liblldb` users may be incomplete. Darwin post-install commands are platform-specific. Windows delay-load behavior depends on compiler/linker support.

## Test/Build Signals
Signals include successful target configuration, enforced layering errors when dependencies are invalid, generated install targets, correct solution folders, and Darwin dSYM/strip install steps when enabled.
