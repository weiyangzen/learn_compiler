# Research: sources/gcc/zlib/old/os2/zlib.def

## Purpose
This module-definition file declares the public export surface for the OS/2 shared zlib DLL. It gives the DLL a library name and description and enumerates the function symbols that consumers of `z.dll` can link against.

## Important APIs/Data Structures
The important structure is the `EXPORTS` list itself. It includes base compression APIs (`compress`, `uncompress`, `deflate*`, `inflate*`), gzip stream APIs (`gzopen`, `gzread`, `gzwrite`, `gzseek`, `gzgets`, etc.), utility helpers (`zError`, `get_crc_table`), and checksum/version entry points (`adler32`, `crc32`, `zlibVersion`).

## Control Flow
There is no runtime control flow in this file; its effect is at link/load time. During DLL creation, the linker reads the `LIBRARY`, `DESCRIPTION`, `CODE`, `DATA`, and `EXPORTS` directives to construct the final OS/2 module metadata and symbol table used by the loader and import-library tools.

## Dependencies
The file depends on the corresponding implementation actually defining all exported symbols with matching names and calling conventions. It is consumed by the OS/2 build logic, specifically the shared-library and import-library steps in the sibling makefile.

## Integration Points
This definition file is the ABI contract between zlib’s OS/2 DLL and external applications. The export list mirrors zlib’s public API surface for that era, and `Makefile.os2` uses it both to link `z.dll` and to derive `zdll.lib`, so any change here directly affects consumer link compatibility.

## Risks
Any mismatch between this export list and the actual compiled objects will surface as link failures or missing-entry-point errors. Since the file reflects an older API set, it may omit newer symbols or preserve legacy ones, which makes version skew a real compatibility risk. Manual export maintenance also invites accidental ABI drift.

## Test/Build Signals
Successful consumption of this file is signaled indirectly by a successful `z.dll` build and import-library generation. At runtime, the OS/2 sample executables linked against `zdll.lib` are the practical validation that the exported names resolve correctly.
