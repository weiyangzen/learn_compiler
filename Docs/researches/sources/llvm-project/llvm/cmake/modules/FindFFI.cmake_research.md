# Research: sources/llvm-project/llvm/cmake/modules/FindFFI.cmake

Source group: `group-006142-efdf5d849610`
Grouped report: `Docs/researches/groups/group-006142-efdf5d849610_research.md`

## `sources/llvm-project/llvm/cmake/modules/FindFFI.cmake`
- Purpose: discovers libffi, verifies that `ffi_call` is linkable, and exports imported shared/static targets.
- Important symbols/configuration: `FFI_FOUND`, `FFI_INCLUDE_DIRS`, `FFI_LIBRARIES`, `FFI_STATIC_LIBRARIES`, `HAVE_FFI_CALL`, `FFI_HEADER`, `HAVE_FFI_H`, `HAVE_FFI_FFI_H`, imported targets `FFI::ffi` and `FFI::ffi_static`.
- Dependencies/integration: uses `PkgConfig`, `CMakePushCheckState`, `CheckCSourceCompiles` or `CheckCXXSourceCompiles`; respects user hints `FFI_REQUIRE_INCLUDE` and `FFI_LIBRARY_DIR`.
- Risks/study notes: success requires not just locating a library file but compiling/linking a tiny program against `ffi_call`, which is stronger than many find modules. Header-path detection supports either `ffi.h` or `ffi/ffi.h`, which downstream code must mirror via the cached `FFI_HEADER`.
