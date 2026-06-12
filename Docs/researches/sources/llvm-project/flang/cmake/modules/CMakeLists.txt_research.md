# Research: sources/llvm-project/flang/cmake/modules/CMakeLists.txt

## Purpose
This file generates and installs Flang CMake package exports, including build-tree and install-tree `FlangConfig.cmake`, version files, and exported target lists.

## Important APIs/Data Structures
Important CMake commands, targets, and generated variables include:
- `include`
- `set`
- `string`
- `get_property`
- `export`
- `configure_file`
- `find_prefix_from_config`
- `extend_path`
- `get_config_exports_includes`
- `if`
- `install_distribution_exports`
- `install`

## Control Flow
CMake evaluates this file during Flang configuration. It expands variables, adds subdirectories or targets, configures generated files, and conditionally installs targets according to LLVM build options.

## Dependencies
The file depends on CMake itself plus LLVM/Flang CMake helpers and generated dependencies named in the source:
- `GNUInstallPackageDir`
- `ExtendPath`
- `FindPrefixFromConfig`
- `LLVM_LIBDIR_SUFFIX`
- `LLVM_INSTALL_PACKAGE_DIR`
- `LLVM_LIBRARY_DIR`
- `LLVM_INSTALL_TOOLCHAIN_ONLY`
- `LLVM_ENABLE_IDE`
- `LLVM_DISTRIBUTION_COMPONENTS`

## Integration Points
Integration is through the enclosing Flang CMake build: target registration, generated package files, example modules, or include-subdirectory traversal become visible to LLVM's normal configure/build/install flow.

## Risks
Package export paths must stay synchronized with LLVM's own CMake package layout; build-tree and install-tree substitutions can silently break downstream `find_package(Flang)` users.

## Test/Build Signals
Build signals are a successful CMake configure, presence of expected generated files or example plugin targets, and no missing-target errors during `ninja`/`cmake --build`.
