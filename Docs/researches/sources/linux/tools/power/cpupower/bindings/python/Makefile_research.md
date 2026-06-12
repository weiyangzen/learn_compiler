# Research: sources/linux/tools/power/cpupower/bindings/python/Makefile

## Purpose

This Makefile generates and builds Python bindings for libcpupower using SWIG.

## Important APIs and Data Structures

Targets include `_raw_pylibcpupower.so`, `raw_pylibcpupower_wrap.o`, `raw_pylibcpupower_wrap.c`, `install`, `uninstall`, and `clean`. Important variables are `CC`, `CFLAGS`, `LDFLAGS`, `HAVE_SWIG`, `HAVE_PYCONFIG`, `PY_INCLUDE`, and `INSTALL_DIR`.

## Control Flow

The build checks for `swig` and `python-config`, generates C wrapper code from `raw_pylibcpupower.swg`, compiles it with Python include flags, links a shared object against libcpupower, and installs the `.so` plus generated Python module into the site-packages directory.

## Dependencies

It depends on a previously installed libcpupower, SWIG, Python development configuration, a Python 3 site-packages path, and the SWIG interface file.

## Integration Points

The bindings expose libcpupower functions to Python scripts and tests such as `test_raw_pylibcpupower.py`.

## Risks

The Makefile assumes `python-config` matches the Python used for installation. Linking against a non-installed or incompatible libcpupower fails at runtime or link time.

## Test and Build Signals

Signals include generated wrapper sources, importable `raw_pylibcpupower`, successful install/uninstall, and the Python test script invoking cpuidle/topology functions.
