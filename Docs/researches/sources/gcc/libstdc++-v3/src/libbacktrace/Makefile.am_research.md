# Research: sources/gcc/libstdc++-v3/src/libbacktrace/Makefile.am

## Purpose
Automake source for the libstdc++-internal `libstdc++_libbacktrace.la` convenience library used by C++23 stacktrace support. It declares sources, selected backend files, compile/link flags, include paths, and symlink rules that pull source files from sibling `libbacktrace` and `libiberty` trees.

## Important APIs/Data Structures
Important build variables are `noinst_LTLIBRARIES`, `libstdc___libbacktrace_la_CPPFLAGS`, `AM_CFLAGS`, `AM_CXXFLAGS`, `obj_prefix`, `libstdc___libbacktrace_la_SOURCES`, `FORMAT_FILES`, `VIEW_FILES`, `ALLOC_FILES`, `EXTRA_*_SOURCES`, `LIBADD`, `LTCOMPILE`, and `LINK`. The `%.c` and `cp-demangle.c` rules describe how source symlinks are created.

## Control Flow
Configure chooses one format/view/allocator backend, Automake expands this file, and the build compiles each selected source under a `std_stacktrace-` shortname prefix with the custom rename header forcibly included. Linking then combines the common sources and the chosen backend objects into the convenience library.

## Dependencies
The build depends on libtool/automake infrastructure, the parent `fragment.am`, `../include`, `../libgcc`, the upstream `libbacktrace` sources, and `libiberty` demangling code. It also depends on configuration variables such as `BACKTRACE_CPPFLAGS`, `FORMAT_FILE`, `VIEW_FILE`, and `ALLOC_FILE`.

## Integration Points
This file is the authoritative editable source for `Makefile.in`. It integrates stacktrace support into libstdc++ while shielding external namespaces via the forced include of `backtrace-rename.h` and while reusing imported sources from adjacent GCC components.

## Risks
Primary risks are build drift between this file and generated `Makefile.in`, mis-specified include paths, and backend-selection mismatches from configure. Because it imports foreign sources by symlink and renames symbols via preprocessor injection, small flag errors can surface as duplicate symbols or namespace pollution.

## Test/Build Signals
Build signals are the successful generation of `Makefile.in`, correct compilation of `std_stacktrace-*` objects, and successful linking of the convenience library when stacktrace-enabled libstdc++ builds run.
