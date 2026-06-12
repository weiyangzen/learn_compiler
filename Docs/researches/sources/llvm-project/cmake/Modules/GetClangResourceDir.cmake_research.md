# Research: sources/llvm-project/cmake/Modules/GetClangResourceDir.cmake

## Purpose
This module computes Clang's resource directory path for install/build configuration code. It supports optional prefix and subdirectory arguments.

## Important APIs/data structures
- Function: `get_clang_resource_dir(out_var [PREFIX prefix] [SUBDIR subdirectory])`.
- Inputs: `CLANG_RESOURCE_DIR`, `CLANG_VERSION_MAJOR`, `PACKAGE_VERSION`, and `LLVM_LIBDIR_SUFFIX`.
- Uses `cmake_parse_arguments` and `cmake_path(APPEND ...)`.

## Control flow
- If `CLANG_RESOURCE_DIR` is defined and nonempty, the resource path starts at `bin` and appends that custom resource dir.
- Otherwise it derives `CLANG_VERSION_MAJOR` from `PACKAGE_VERSION` when needed and uses `lib${LLVM_LIBDIR_SUFFIX}/clang/${CLANG_VERSION_MAJOR}`.
- Optional `PREFIX` prepends a base path; optional `SUBDIR` appends a child path.
- The final value is returned through `PARENT_SCOPE`.

## Dependencies
- Depends on CMake path APIs and version variables provided by LLVM/Clang configuration.
- `PACKAGE_VERSION` must begin with digits if used to infer the major version.

## Integration points
- Used by runtime/library install rules that need to place files under Clang's resource directory.
- Keeps custom `CLANG_RESOURCE_DIR` layouts and default versioned layouts behind one helper.

## Risks
- A custom resource dir changes the base from `lib/...` to `bin/...`, so callers must understand the layout distinction.
- Missing or unusual `PACKAGE_VERSION` can lead to an empty or wrong major version.
- Paths are assembled as strings after optional `cmake_path` use; callers still need correct install context.

## Test/build signals
- Configure signal: callers receive expected paths for default, custom, prefixed, and subdir cases.
- Install signal: Clang resource files are placed where the driver expects to find them.
