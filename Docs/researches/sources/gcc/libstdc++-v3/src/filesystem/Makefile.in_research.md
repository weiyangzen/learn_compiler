# Research: sources/gcc/libstdc++-v3/src/filesystem/Makefile.in

## Purpose
This generated makefile template expands the filesystem subtree build into concrete configured rules for the installable and convenience libraries.

## Important APIs/Data Structures
- Generated variables such as `cxx11_abi_sources`, `sources`, `AM_CXXFLAGS`, `CONFIG_CXXFLAGS`
- Targets `libstdc++fs.la` and `libstdc++fsconvenience.la`
- Automake/libtool install, uninstall, clean, and regeneration rules

## Control Flow
The generated build flow:
1. Configure substitutions decide whether `cxx11_abi_sources` is empty or contains the COW wrapper files.
2. Both filesystem libraries are linked from the configured object list.
3. Automake-generated maintenance targets rebuild `Makefile.in`/`Makefile` when sources or configure inputs change.
4. Install/uninstall and clean targets operate through libtool with configured paths.

## Dependencies
- Generated from `Makefile.am`, automake, autoconf, and configure substitutions.
- Uses configured toolchain variables such as `CXX`, `LIBTOOL`, and installation paths.

## Integration Points
- This is the build artifact `make` actually consumes in configured source trees.
- Carries the dual-ABI source selection and dual-library output model from `Makefile.am`.

## Risks
- Generated file; manual edits are ephemeral.
- Stale regeneration can hide differences between declarative source and active build rules.
- Dual-ABI conditional expansion changes the final source list materially.

## Test/Build Signals
- The configured `cxx11_abi_sources` expansion is an important signal when auditing a specific build.
- Validation is successful build/install/clean behavior for both library targets.
