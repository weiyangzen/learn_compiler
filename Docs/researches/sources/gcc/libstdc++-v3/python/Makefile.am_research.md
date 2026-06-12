# Research: sources/gcc/libstdc++-v3/python/Makefile.am

## Purpose
Defines the automake source for installing libstdc++'s GDB Python support: the `gdb.py` hook plus the `libstdcxx` pretty-printer and xmethod modules.

## Important APIs/Data Structures
- `pythondir`: installation root for Python modules, selected by `ENABLE_PYTHONDIR`.
- `debug_gdb_py`: conditional switch based on `GLIBCXX_BUILD_DEBUG`.
- `nobase_python_DATA`: distributed Python module files under `libstdcxx/`.
- Targets: `all-local`, `gdb.py`, and `install-data-local`.

## Control Flow
`all-local` always generates `gdb.py` from `hook.in` and the configured paths. Installation first ensures `$(toolexeclibdir)` exists, then inspects `libstdc++.la` to derive the real library filename and installs the hook as `<real-libname>-gdb.py`. When debug builds are enabled, it also writes a modified `debug-gdb.py` whose `libdir` points at a `debug` subdirectory and installs that alongside the main hook.

## Dependencies
Includes `$(top_srcdir)/fragment.am` and uses standard shell tools (`sed`), libtool metadata in `libstdc++.la`, directory helpers such as `mkdir_p`, and configure variables like `python_mod_dir`, `gcc_version`, and `toolexeclibdir`.

## Integration Points
This makefile is the packaging layer for the Python modules in `libstdcxx/` and the GDB auto-load hook. It bridges build-time paths into the generated `gdb.py` script and places the hook next to the final library so GDB can auto-discover the printers.

## Risks
The install rule depends on parsing `libstdc++.la`; if the `.la` file is absent or shaped unexpectedly, hook naming breaks. The generated debug hook rewrites only the `libdir` assignment line, so changes in `hook.in` format could silently invalidate that substitution.

## Test/Build Signals
The presence of `all-local: gdb.py`, `nobase_python_DATA`, and the special install rule for `<libname>-gdb.py` are the main build signals. Debug builds are externally visible through installation of the extra `debug/<libname>-gdb.py` hook.
