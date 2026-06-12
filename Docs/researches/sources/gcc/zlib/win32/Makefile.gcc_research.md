# Research: sources/gcc/zlib/win32/Makefile.gcc

## Purpose
This makefile builds zlib for Windows with GCC-compatible toolchains such as MinGW and Cygwin, producing both static and shared libraries plus static-linked and DLL-linked test executables. It also provides install and uninstall targets for distributing headers, archives, import libraries, and optionally the DLL.

## Important APIs/Data Structures
Key outputs are `libz.a`, `zlib1.dll`, and `libz.dll.a`, controlled by variables like `STATICLIB`, `SHAREDLIB`, `IMPLIB`, `SHARED_MODE`, `BINARY_PATH`, `INCLUDE_PATH`, and `LIBRARY_PATH`. Important targets are `all`, `test`, `testdll`, `install`, `uninstall`, and `clean`, along with `example.exe`, `minigzip.exe`, `example_d.exe`, and `minigzip_d.exe`.

## Control Flow
The makefile compiles objects from the shared zlib source set, archives the static library, links the DLL using `win32/zlib.def` plus a resource object, and lets the import library be emitted as a side effect. It then links static and DLL-backed versions of the sample programs. `test` validates the static executables, `testdll` validates the import-library path, and `install` checks that destination paths are defined before copying headers, archives, optional shared artifacts, and a generated `zlib.pc` pkg-config file.

## Dependencies
This build depends on GCC, `ar`, `windres`, `strip`, a shell with `cp`, `rm`, and `mkdir`, and the Windows export-definition/resource files under `win32/`. It assumes the DLL should be named `zlib1.dll` for MinGW-like targets and warns that other platforms should rename it.

## Integration Points
This is one of the main Windows distribution build files. It ties together `win32/zlib.def`, `win32/zlib1.rc`, public headers, and the sample programs, and it is the clearest script in this subset for validating both static and dynamic link modes on Windows-like GCC environments.

## Risks
The install path contract is strict: missing `INCLUDE_PATH`, `LIBRARY_PATH`, or `BINARY_PATH` fails installation. The note about non-MinGW platforms needing a different DLL name is a real compatibility risk if ignored. Like other manual makefiles, its object list must stay synchronized with zlib source changes.

## Test/Build Signals
Strong signals are successful creation of `libz.a`, `zlib1.dll`, `libz.dll.a`, and all four sample executables. `test` and `testdll` are explicit runtime checks for the static and DLL link paths, and successful pkg-config generation during `install` signals packaging correctness.
