# Research: sources/llvm-project/llvm/cmake/modules/Findzstd.cmake

Source group: `group-006142-efdf5d849610`
Grouped report: `Docs/researches/groups/group-006142-efdf5d849610_research.md`

## `sources/llvm-project/llvm/cmake/modules/Findzstd.cmake`
- Purpose: locates zstd headers and shared/static libraries and exposes whichever imported targets are valid on the platform.
- Important symbols/configuration: `zstd_INCLUDE_DIR`, `zstd_LIBRARY`, `zstd_STATIC_LIBRARY`, `zstd_FOUND`; imported targets `zstd::libzstd_shared` and `zstd::libzstd_static`; `zstd_STATIC_LIBRARY_SUFFIX` handles MSVC naming quirks.
- Dependencies/integration: uses `find_package_handle_standard_args`; on Windows/Cygwin it derives DLL location from import-lib location and install dir conventions.
- Risks/study notes: shared-vs-static classification is regex-based on filenames and explicitly excludes `.dll.a` from “static”. Consumers need to link the correct imported target because both may exist.
