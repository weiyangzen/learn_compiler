# Research: sources/llvm-project/compiler-rt/cmake/Modules/CompilerRTDarwinUtils.cmake

## Purpose
This module implements Darwin-specific compiler-rt discovery and library construction. It finds Apple SDKs, tests supported architectures, filters Darwin builtins, builds per-architecture static libraries, and combines them into universal archives with `lipo`.

## Important APIs/Data Structures
Important functions and macros include `find_darwin_sdk_dir`, `find_darwin_sdk_version`, `darwin_get_toolchain_supported_archs`, `darwin_test_archs`, `darwin_filter_host_archs`, `darwin_find_excluded_builtins_list`, `darwin_add_builtin_library`, `darwin_lipo_libs`, `darwin_filter_builtin_sources`, `darwin_add_builtin_libraries`, and `darwin_add_embedded_builtin_libraries`. Core data is carried in variables such as `DARWIN_<os>_SYSROOT`, `DARWIN_<os>_ARCHS`, `DARWIN_<os>_BUILTIN_ARCHS`, `DARWIN_<os>_CFLAGS`, `DARWIN_EXCLUDE_DIR`, and per-OS lipo lists.

## Control Flow
SDK helpers query `xcrun`, cache sysroot paths, and validate SDK version strings. Architecture probing either uses compile-only checks or linkable `try_compile` tests with per-platform flags. Builtin generation loops over OSes, intersects supported architecture sets, reads exclusion lists, filters sources, creates single-slice static libraries, and then creates fat archives via `darwin_lipo_libs`.

## Dependencies
The module includes `CompilerRTUtils` and `BuiltinTests`. It expects Apple tools such as `xcrun`, `lipo`, `sysctl`, the platform linker, and SDK metadata. It also depends on source-side Darwin exclusion lists and macho embedded symbol lists when building embedded libraries.

## Integration Points
`base-config-ix.cmake`, `builtin-config-ix.cmake`, and `config-ix.cmake` use these helpers to determine Apple platform support. Builtins CMake files call the library-generation macros to produce `clang_rt.*` archives consumed by the compiler driver.

## Risks
Apple SDK layout, internal SDK availability, and deployment target semantics are version-sensitive. Architecture filtering differs between compile-only and link tests, so cached variables can mask toolchain changes. The file also contains duplicated or suspicious constructs, such as repeated `cmake_pop_check_state` and variable spellings around simulator target flags, which increases maintenance risk.

## Test/Build Signals
Signals include CMake status lines for detected SDKs and supported arches, `CAN_TARGET_<os>_<arch>` cache values, generated `.sources.txt` files, per-slice static library targets, lipo archive outputs, and install targets created through `add_compiler_rt_install_targets`.
