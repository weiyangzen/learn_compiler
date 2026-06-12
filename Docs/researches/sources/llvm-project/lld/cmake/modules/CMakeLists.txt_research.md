# Research: sources/llvm-project/lld/cmake/modules/CMakeLists.txt

## Purpose
Generates and installs LLD CMake package configuration files and target exports for build-tree and install-tree consumers.

## Important APIs/Data Structures
Important variables include `LLD_INSTALL_PACKAGE_DIR`, `lld_cmake_builddir`, `LLVM_INSTALL_PACKAGE_DIR`, `llvm_cmake_builddir`, `LLD_CONFIG_*`, and `LLD_EXPORTS`. It uses `export`, `configure_file`, `find_prefix_from_config`, `extend_path`, `get_config_exports_includes`, and `install_distribution_exports`.

## Control Flow
The script computes build/install package paths, exports collected LLD targets to `LLDTargets.cmake`, configures `LLDConfig.cmake` and version files for the build tree, configures relocatable install-tree variants, and installs them unless toolchain-only installation is requested.

## Dependencies
Depends on CMake helper modules `GNUInstallPackageDir`, `ExtendPath`, and `FindPrefixFromConfig`, plus template files `LLDConfig.cmake.in` and `LLDConfigVersion.cmake.in`.

## Integration Points
Connects the target list accumulated by `AddLLD.cmake` to downstream `find_package(LLD)` use and LLVM distribution packaging.

## Risks
Absolute versus relative package paths are easy to get wrong. Missing exports or bad include dirs break downstream CMake consumers even when LLD itself builds.

## Test/Build Signals
Configuration, install, and downstream package-consumption builds are the primary signals. Distribution builds using `LLVM_DISTRIBUTION_COMPONENTS` exercise the dummy `lld-cmake-exports` target.
