# Research: sources/gcc/libstdc++-v3/python/Makefile.in

## Purpose
Generated automake output for the `python` subdirectory, used by the configured build to stage and install libstdc++'s GDB Python modules and hook script.

## Important APIs/Data Structures
- Generated variables such as `subdir = python`, `DATA = $(nobase_python_DATA)`, `DIST_COMMON`, and `CONFIG_HEADER`.
- The preserved module list in `nobase_python_DATA`.
- Custom targets `all-local`, `gdb.py`, and `install-data-local`, plus standard automake targets for install, uninstall, and regeneration.

## Control Flow
Automake handles the generic `all-am` and `install-data-am` targets, then dispatches to the custom `all-local` recipe that synthesizes `gdb.py`. `install-nobase_pythonDATA` copies the package modules under `$(pythondir)`, while `install-data-local` installs the generated hook under a library-derived filename in `$(toolexeclibdir)` and optionally emits the debug hook variant.

## Dependencies
Depends on configure substitutions, `fragment.am`, the full autotools regeneration chain in `am__aclocal_m4_deps`, and shell tools used in the custom recipes. The generated file also depends on `hook.in` and `libstdc++.la` at install time.

## Integration Points
This is the build-consumed version of the Python packaging rules. It binds the `libstdcxx` module tree into automake's `DATA` installation machinery and links the subtree to GDB's auto-load convention via `gdb.py`.

## Risks
As a generated file, it should not be edited directly. The split between module installation under `$(pythondir)` and hook installation under `$(toolexeclibdir)` means partial installs can produce confusing debugger behavior if one half is missing.

## Test/Build Signals
Signals include `DATA = $(nobase_python_DATA)`, the generated `gdb.py` target, and the explicit `install-nobase_pythonDATA`/`install-data-local` recipes. The automake refresh rules show that the file is rebuilt from `Makefile.am` and configure inputs.
