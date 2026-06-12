# Research: sources/gcc/zlib/contrib/vstudio/vc14/zlibvc.def

## Purpose
Defines the Windows DLL export surface for the Visual Studio 2015 zlib/minizip build.

## Important APIs/data structures
- Declares the library version as `1.3.1`.
- Exports the standard checksum, compression, decompression, and gzip-file APIs.
- Exports minizip/unzip routines including ZIP64-capable writers and Win32-specific file callback fillers.
- Includes `crc32_z`, `adler32_z`, and checksum-combine generation/operator exports, linking the DLL ABI to newer core checksum work.

## Control flow
- Non-executable DEF manifest consumed at link time.
- Symbol ordering preserves historical ordinal allocation and keeps later API additions appended.

## Dependencies
- Depends on the vc14 Visual Studio solution/project and the compiled implementations for all exported functions.
- Must stay aligned with source files like `zip.c`, unzip implementation files, and `crc32.c`.

## Integration points
- Exposes core and contrib APIs through one Windows DLL contract.
- Supports the `zlibwapi.dll`/WinAPI usage model documented in `contrib/vstudio/readme.txt`.

## Risks
- ABI maintenance burden remains high because ordinals are explicit and contrib APIs are included.
- Version labeling as `1.3.1` in the DEF file must stay synchronized with the rest of the Windows packaging story.
- Consumers can compile successfully yet fail at runtime if calling-convention macros do not match.

## Test/build signals
- Strong build signal for a maintained vc14 Windows path.
- Presence of extended checksum exports suggests the file tracks post-1.2.x API evolution.
- No standalone test mechanism is present in this manifest.
