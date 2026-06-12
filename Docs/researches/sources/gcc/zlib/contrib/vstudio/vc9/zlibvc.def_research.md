# Research: sources/gcc/zlib/contrib/vstudio/vc9/zlibvc.def

## Purpose
Defines the exported function list and ordinals for the Visual Studio 2008 zlib/minizip DLL build.

## Important APIs/data structures
- Declares library `VERSION 1.3.1`.
- Core zlib exports include checksum, streaming, `gz*`, compression-bound, and compile-flag helpers.
- Contrib exports include unzip traversal APIs, minizip writing APIs, ZIP64-capable entry points, and Win32 callback fillers.
- Exports late-added checksum-combine helpers, showing the vc9 project files were refreshed to a newer zlib API set even though the toolchain is old.

## Control flow
- Linker manifest only, not executable logic.
- Functions are pinned to explicit ordinals, preserving Windows ABI compatibility.

## Dependencies
- Depends on the vc9 Visual Studio solution/project referenced in `contrib/vstudio/readme.txt`.
- Must correspond to the implementation objects for both zlib core and MiniZip/unzip code.

## Integration points
- Exposes APIs implemented by `crc32.c`, `zip.c`, and companion unzip/core files through the vc9 DLL.
- Supports legacy Windows consumers that still build with older MSVC versions.

## Risks
- Very old toolchain target combined with modern API surface increases maintenance friction.
- DEF-file ABI management remains manual and fragile.
- Mixing contrib and core APIs in one DLL widens compatibility obligations.

## Test/build signals
- The readme explicitly references `vc9\\zlibvc.sln`, making this DEF file part of an intended supported build path.
- Inclusion of ZIP64 and modern checksum exports indicates active forward-porting of the ABI manifest.
- As with other DEF files, actual validation requires successful build/import tests outside this file.
