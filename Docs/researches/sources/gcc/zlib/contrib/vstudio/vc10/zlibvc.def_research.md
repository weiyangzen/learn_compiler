# Research: sources/gcc/zlib/contrib/vstudio/vc10/zlibvc.def

## Purpose
Defines the export table for the Visual Studio 2010 Windows DLL build of zlib plus minizip/unzip helpers. It establishes the public symbol set and ordinal numbers for the produced library.

## Important APIs/data structures
- DLL metadata: `LIBRARY`, comment banner, and `VERSION 1.3.1`.
- Core zlib exports include `adler32`, `crc32`, `deflate*`, `inflate*`, `gz*`, `compress*`, `uncompress*`, and `zlibCompileFlags`.
- Minizip/unzip exports include `unzOpen*`, `unzReadCurrentFile`, `zipOpen*`, `zipWriteInFileInZip`, `zipClose*`, and `fill_win32_filefunc*`.
- Newer CRC combination APIs are exported: `crc32_combine_gen`, `crc32_combine_gen64`, and `crc32_combine_op`.

## Control flow
- This is not executable code. The file acts as a declarative ABI manifest consumed by the Windows linker when producing the DLL.
- Ordinals group related APIs loosely: core zlib first, unzip/minizip next, then later-added compatibility exports.

## Dependencies
- Depends on the corresponding Visual Studio project and the implementation objects for all listed symbols.
- Assumes WINAPI/C calling-convention choices already match the project configuration described in `contrib/vstudio/readme.txt`.
- References symbols implemented across the zlib core and contrib MiniZip files.

## Integration points
- Exposes `zip.c` functionality to Windows DLL consumers.
- Exposes `crc32.c` public APIs as stable DLL symbols.
- Serves as the ABI contract for applications linking against the vc10 build.

## Risks
- Ordinal-based export files are brittle: removing or reordering symbols can break binary compatibility.
- The file aggregates core zlib and contrib APIs in one DLL surface, increasing compatibility burden across releases.
- Any mismatch between this export list and project/compiler calling conventions would create hard-to-debug runtime failures.

## Test/build signals
- The export list itself is a build signal that the vc10 DLL is expected to publish both zlib and minizip entry points.
- Inclusion of late-added CRC APIs indicates the DEF file was maintained alongside evolving core functionality.
- Runtime validation would need an import/link test; none is present in this file.
