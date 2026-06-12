# Research: sources/gcc/libphobos/m4/gcc_support.m4

## Purpose
This macro file provides GCC-build-tree-specific support, mainly the ability to run D compiler probes against the local druntime headers before the runtime is installed.

## Important APIs/data structures
- Macros: `PHOBOS_ABS_SRCDIR` and `WITH_LOCAL_DRUNTIME`.
- Cached variable: `phobos_cv_abs_srcdir`.

## Control flow
- `PHOBOS_ABS_SRCDIR` resolves and caches the absolute `libphobos` source path.
- `WITH_LOCAL_DRUNTIME` temporarily rewrites `GDCFLAGS` to disable installed druntime usage and prepend the local `libdruntime` include path, then executes a caller-provided macro body before restoring flags.

## Dependencies
- Depends on standard shell path resolution and Autoconf cache helpers.
- Assumes GCC source-tree layout where `libdruntime` is adjacent to this macro file’s consumer.

## Integration points
- Used throughout `configure.ac` and sibling macros to make D-language feature probes self-contained inside the source tree.
- Critical for bootstrap or in-tree builds where no installed druntime exists yet.

## Risks
- Path assumptions are source-tree specific; unusual out-of-tree arrangements can break local include injection.
- Because it rewrites `GDCFLAGS`, nested or incorrectly restored use would contaminate later probes.

## Test/build signals
- Not a runtime feature signal, but a build-enablement primitive: if it fails, many D-based configure checks cannot run before druntime exists.
