# Research: sources/llvm-project/bolt/tools/driver/CMakeLists.txt

## Purpose
This CMake file builds the main `llvm-bolt` driver and creates `perf2bolt` and `llvm-boltdiff` symlinks.

## Important APIs/data structures
It conditionally sets `BOLT_DRIVER_DEPS` to `bolt_rt`, declares `llvm-bolt` with `add_bolt_tool`, links `LLVMBOLTProfile`, `LLVMBOLTRewrite`, and `LLVMBOLTUtils`, and includes BOLT library headers.

## Control flow
CMake computes runtime dependencies, declares the executable from `llvm-bolt.cpp`, links libraries, creates tool symlinks, adds the `bolt` dependency, and updates include directories.

## Dependencies
It depends on configured BOLT targets, LLVM MC/object/support libraries, optional BOLT runtime, and BOLT profile/rewrite/util libraries.

## Integration points
This is the build definition for three user-facing command modes: optimizer, profile aggregator, and diff tool.

## Risks
Runtime support must be present when `BOLT_ENABLE_RUNTIME` is enabled. Symlink names are part of mode dispatch in the C++ driver.

## Test/build signals
Building `bolt` should build `llvm-bolt`, and installed or build-tree symlinks should invoke `perf2bolt` and `llvm-boltdiff` behavior.
