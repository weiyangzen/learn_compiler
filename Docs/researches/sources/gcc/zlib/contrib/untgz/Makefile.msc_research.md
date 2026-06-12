# Research: sources/gcc/zlib/contrib/untgz/Makefile.msc

## Purpose
Provides the Microsoft C compiler build recipe for `untgz.exe`, the Windows build of the gzip-tar extraction utility.

## Important APIs/data structures
- Targets: `untgz.exe`, `untgz.obj`, `..\\..\\zlib.lib`, and `clean`.
- Toolchain configuration: `CC=cl`, `CFLAGS=-MD`.
- Uses the root zlib Windows build file `win32\\makefile.msc` to produce `zlib.lib`.

## Control flow
- `untgz.obj` is compiled from `untgz.c` with the zlib root include path.
- `untgz.exe` links the object file against `..\\..\\zlib.lib`.
- If the library is missing, the recipe changes to the zlib root, runs `$(MAKE) -f win32\\makefile.msc`, and then returns to `contrib\\untgz`.
- `clean` deletes the object and executable with Windows `del` commands.

## Dependencies
- Requires the Microsoft C toolchain and NMAKE-compatible make semantics.
- Depends on the zlib root Windows build scripts and `zlib.h`.
- Assumes an in-tree Windows build environment.

## Integration points
- Windows build counterpart to `contrib/untgz/Makefile`.
- Connects `untgz.c` to the canonical zlib static library built from the root `win32` makefile.
- Supports the `_WIN32` code paths in `untgz.c` such as `mkdir`, `access`, and file-time handling shims.

## Risks
- Like the Unix Makefile, this is tightly coupled to an in-tree build and manual invocation.
- `-MD` ties the binary to the MSVC runtime DLL choice; that may matter for redistribution.
- No test target or post-build validation is included.

## Test/build signals
- Primary signal is successful compilation and linkage against `zlib.lib`.
- The explicit dependency on `win32\\makefile.msc` shows that `untgz` was intended to build within the standard Windows zlib workflow.
- Absence of runtime tests means extraction behavior must be checked manually.
