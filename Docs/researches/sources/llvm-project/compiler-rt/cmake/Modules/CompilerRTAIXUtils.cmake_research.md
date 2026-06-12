# Research: sources/llvm-project/compiler-rt/cmake/Modules/CompilerRTAIXUtils.cmake

## Purpose
This module provides AIX-specific helpers for compiler-rt, especially packaging `libatomic` shared objects into an AIX archive and selecting appropriate link flags/type.

## Important APIs/data structures
- Functions: `get_aix_libatomic_default_link_flags(link_flags export_list)` and `get_aix_libatomic_type(type)`.
- Macro: `archive_aix_libatomic(name libname ARCHS ... PARENT_TARGET ...)`.
- Uses `CAN_TARGET_<arch>`, `CMAKE_AR`, `CMAKE_STRIP`, `LLVM_LIBRARY_OUTPUT_INTDIR`, `CMAKE_INSTALL_PREFIX`, and compiler-rt output/install directory helpers.

## Control flow
- Link-flag helper returns AIX linker options including `-G`, no-entry/module flags, export-list use, and libc linkage.
- Type helper returns `MODULE` for AIX libatomic.
- Archive macro scans requested architectures, finds existing dynamic targets named `<name>-dynamic-<arch>`, copies each target file to `libatomic.so.1`, strips export data with AIX strip flags, and collects objects.
- If objects exist, it creates an archive with `ar -X32_64`, installs it, creates an `aix-<libname>` target, and makes the parent target depend on it.

## Dependencies
- Includes `CompilerRTUtils` for output/install helpers.
- Depends on AIX toolchain behavior for `ar`, `strip`, module libraries, and shared-object-in-archive packaging.

## Integration points
- Used by compiler-rt runtime CMake files that build AIX libatomic variants.
- Connects architecture-specific dynamic compiler-rt targets to a top-level installed `libatomic.a` archive.

## Risks
- Target naming must remain consistent with `add_compiler_rt_runtime(<name> SHARED ...)` comments; mismatches silently skip arch objects.
- Archive/install directory selection changes depending on LLVM top-level output variables.
- AIX-specific flags are difficult to validate on non-AIX builders.

## Test/build signals
- Configure/build signal: for targetable AIX architectures, dynamic targets produce copied `libatomic.so.1` files and an archive target.
- Install signal: `libatomic.a` is installed to the selected AIX library directory and parent targets depend on the archive.
