# Research: sources/gcc/zlib/contrib/vstudio/vc17/zlibvc.def

## Purpose
Declares the exported symbols for the modern Visual Studio Windows DLL build represented by the `vc17` directory, again combining core zlib and MiniZip/unzip APIs.

## Important APIs/data structures
- Library version marker is `1.3.1`.
- Core symbol set includes `adler32`, `crc32`, `deflate*`, `inflate*`, `gz*`, `compressBound`, `deflateBound`, and related helpers.
- Archive contrib symbols include `unz*`, `zip*`, and `fill_win32_filefunc*`.
- Newer checksum combination exports `crc32_combine_gen`, `crc32_combine_gen64`, and `crc32_combine_op` are present.

## Control flow
- Declarative export file only.
- Maintains the same ordinal pattern as older Visual Studio DEF files, signaling ABI continuity across toolchain generations.

## Dependencies
- Depends on a matching project setup for the `vc17` Windows build.
- Must match implementations from zlib core and contrib sources.
- Interpreted in the broader Windows build context documented in `contrib/vstudio/readme.txt`, though that readme refers to `vc143` for Visual Studio 2022 naming.

## Integration points
- Exposes `zip.c` and `crc32.c` public entry points to downstream DLL consumers on newer MSVC toolchains.
- Continues the historical policy of packaging MiniZip into the Windows DLL surface.

## Risks
- The readme/dir naming mismatch (`vc143` vs `vc17`) can confuse maintainers about which project generation this DEF belongs to.
- Manual ABI curation remains error-prone.
- Binary compatibility obligations increase with the large combined export surface.

## Test/build signals
- The near-identical export list across VC versions is a compatibility signal.
- Presence of the latest checksum APIs indicates the DEF was updated for current zlib functionality.
- No executable validation is embedded in the file.
