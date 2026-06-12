# Research: sources/llvm-project/compiler-rt/cmake/Modules/AddCompilerRT.cmake

## Purpose
This module defines the core CMake functions and macros used by compiler-rt subprojects to create runtime libraries, object libraries, tests, resources, scripts, custom libc++ builds, debug-info externalization, and lit site configurations.

## Important APIs/data structures
- Target/output helpers: `set_target_output_directories`, `add_compiler_rt_component`, `set_output_name`, and `format_object_libs`.
- Runtime helpers: `add_compiler_rt_object_libraries` and `add_compiler_rt_runtime`.
- Test helpers: `generate_compiler_rt_tests` and `add_compiler_rt_test`.
- Resource/script/config helpers: `add_compiler_rt_resource_file`, `add_compiler_rt_script`, and `add_compiler_rt_cfg`.
- External/runtime helpers: `add_custom_libcxx`, `rt_externalize_debuginfo`, and `configure_compiler_rt_lit_site_cfg`.

## Control flow
- Object-library and runtime functions parse arguments, split Apple OS builds from non-Apple architecture builds, validate `CAN_TARGET_<arch>`, merge target-specific flags, add object/static/shared/module targets, set output/install directories, attach dependencies, and register install targets.
- `add_compiler_rt_runtime` handles GPU shared-library suppression, no-LTO/no-PGO flags, builtins library lookup, per-target naming, Apple codesigning, Windows import-library naming, and optional dSYM/strip steps.
- Test helpers compile test sources into objects and link them with the test compiler into custom targets attached to a suite.
- Custom libc++ support uses `ExternalProject_Add` to configure/build/install a private libc++/libc++abi tree with selected passthrough variables.

## Dependencies
- Includes `ExternalProject`, `CompilerRTUtils`, and `HandleCompilerRT`.
- Depends heavily on variables established by compiler-rt top-level configuration: architecture lists, target flags, output/install directory helpers, test compiler variables, linker support flags, Apple Darwin variables, and runtime registration hooks.
- Uses platform tools such as `codesign`, `xcrun`, CMake, compiler drivers, and archive/install tools.

## Integration points
- This is the main abstraction layer used by `compiler-rt/lib/*`, `unittests`, and `test` CMake files to define actual runtime artifacts.
- Connects compiler-rt target creation with LLVM runtime component registration and install component handling.
- Bridges test binary generation into compiler-rt's lit suites.

## Risks
- Naming and directory logic must match Clang driver lookup rules, especially with `LLVM_ENABLE_PER_TARGET_RUNTIME_DIR`, Android i386, ARM hard-float, Apple OS suffixes, and Windows dynamic names.
- Manual OBJECT runtime compilation bypasses normal CMake target behavior and is sensitive to compile-command template substitutions.
- Apple codesign and debug-info paths depend on tool availability and linker behavior.
- Custom libc++ ExternalProject configuration passes many cache variables and can break under cross-builds or generator changes.

## Test/build signals
- Configure signal: runtime functions create expected targets without fatal architecture or type errors.
- Build signal: generated object/static/shared/module runtime libraries appear in expected output directories and install components are registered.
- Test signal: compiler-rt test suites build linked test binaries and generated lit site configs resolve per-configuration paths correctly.
