# Research: sources/gcc/zlib/win32/zlib.def

## Purpose
This definition file declares the exported symbol list for the Windows zlib DLL build. It is the concrete ABI surface that `zlib1.dll` exposes to external consumers on Win32.

## Important APIs/Data Structures
The main structure is the categorized `EXPORTS` section. It includes basic stream functions, advanced deflate/inflate configuration routines, utility APIs like `compress`, `uncompress`, and the entire gz* family, large-file variants such as `gzopen64`, checksum functions like `adler32` and `crc32`, and internal-entry-point-style exports required for compatibility such as `deflateInit_`, `inflateInit2_`, `gzgetc_`, `inflateUndermine`, `inflateValidate`, and `gzopen_w`.

## Control Flow
The file has no runtime logic; it participates at link time. Windows linkers consume it to assign the DLL export table, and build scripts use it when producing the shared library and associated import library.

## Dependencies
It depends on the implementation objects actually defining each exported symbol with matching names and on the Windows makefiles that pass it to the linker. It also needs to stay aligned with `zlib.h` and the ABI policy described in `DLL_FAQ.txt`.

## Integration Points
`win32/zlib.def` is the key ABI link between zlib’s source code and the official `zlib1.dll` binary. `Makefile.gcc` and `Makefile.msc` both use it when linking the shared library, and external applications consume the resulting import libraries generated from this export list.

## Risks
Manual export lists are easy to desynchronize from the implementation or the documented public API. Because this file includes both public and compatibility-oriented/internal-looking exports, accidental removals can break existing consumers even if the public API seems unchanged. Name-based export stability is therefore a critical maintenance constraint.

## Test/Build Signals
Successful DLL and import-library generation is the immediate build signal that this file is syntactically and semantically acceptable to the linker. Runtime validation comes from the DLL-linked sample binaries `example_d.exe` and `minigzip_d.exe` starting and executing successfully against the produced `zlib1.dll`.
