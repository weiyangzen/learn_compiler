# Research: sources/linux/tools/perf/util/setup.py

## Purpose

This Python script builds the perf Python extension module named `perf`. It adapts compiler flags from the perf/Linux build environment, works around unsupported Clang options inherited from Python's sysconfig, defines custom setuptools build/install directories, and compiles `tools/perf/util/python.c` into a Python extension.

## Important APIs/Data Structures

- Environment inputs: `CC`, `srctree`, `CFLAGS`, `PYTHON_EXTBUILD_LIB`, and `PYTHON_EXTBUILD_TMP`.
- `clang_has_option(option)` probes whether the configured compiler accepts a flag by compiling `tools/build/feature/test-hello.c`.
- `build_ext` overrides `finalize_options()` to set `build_lib` and `build_temp` from environment-provided paths.
- `install_lib` overrides `finalize_options()` to install from the same build library directory.
- `Extension('perf', sources=[src_perf + '/util/python.c'], include_dirs=['util/include'], extra_compile_args=cflags)` defines the compiled module.

## Control Flow

The script first reads and validates `CC`, splitting out extra compiler options for Yocto-style values such as `CC="cc --sysroot=..."`. It detects Clang by running `cc -v`. It then validates `srctree` and defines the feature-test source directory.

If using Clang, it edits Python sysconfig `CFLAGS` and `OPT` in place to remove flags that the active Clang does not support, including CET, control-flow protection, stack-clash protection, stack protector, semantic interposition, LTO, tree-loop distribution, and variable-location-view flags. It then builds the extension-specific `cflags` list from `CFLAGS`, adds warning suppressions and strict-aliasing controls, and selects Clang- or GCC-specific cast-function warning flags.

Finally it creates the setuptools `Extension` and calls `setup()` with metadata and custom command classes.

## Dependencies

The script depends on Python setuptools, sysconfig, subprocess execution of the configured C compiler, and the Linux source tree layout under `tools/perf` and `tools/build/feature`. It expects the perf build system to provide environment variables and output directories.

## Integration Points

- Invoked by the perf build when Python extension support is enabled.
- Compiles `sources/linux/tools/perf/util/python.c` through the `srctree` path rather than through a package-local source list.
- Uses `util/include` as an include directory for perf utility headers.
- Coordinates with build-system-provided temporary/output directories so the extension lands where perf expects it.

## Risks

- `cc.split()` is simpler than full shell parsing for the original `CC` value; complex quoted compiler paths/options may not split correctly.
- Compiler probing repeatedly spawns compiler processes, which can slow builds and depends on feature-test files being present.
- The script mutates sysconfig variables globally within the process for Clang builds, which could affect other extensions if they were built in the same invocation.
- Missing `CC`, `srctree`, or build directory environment variables causes assertion failures or invalid setuptools paths.
- Flag removal is pattern-based and may miss variant spellings or remove text unexpectedly if Python sysconfig changes format.

## Test/Build Signals

- Build succeeds when `CC`, `srctree`, `PYTHON_EXTBUILD_LIB`, and `PYTHON_EXTBUILD_TMP` are set correctly and Python headers are available.
- Clang builds should show unsupported Python sysconfig flags being removed by probe rather than causing compiler failures.
- GCC builds should include `-Wno-cast-function-type`; Clang builds should include `-Wno-unused-command-line-argument` and optionally `-Wno-cast-function-type-mismatch`.
- A successful output is an importable `perf` Python extension module built from `tools/perf/util/python.c`.
