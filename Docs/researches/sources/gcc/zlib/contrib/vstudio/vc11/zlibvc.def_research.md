# Research: sources/gcc/zlib/contrib/vstudio/vc11/zlibvc.def

## Purpose
Specifies the exported DLL symbols and ordinals for the Visual Studio 2012 Windows build of zlib with minizip support.

## Important APIs/data structures
- Declares `VERSION 1.3.1`.
- Exports the same major families as the vc10 definition: core `deflate/inflate`, `gz*`, checksum APIs, unzip APIs, minizip write APIs, and Win32 filefunc helpers.
- Includes ZIP64-related writer exports such as `zipOpen64`, `zipOpenNewFileInZip4_64`, and `zipCloseFileInZipRaw64`.
- Includes modern CRC-combine operator exports through ordinal `178`.

## Control flow
- Declarative linker input only; no runtime logic.
- Functions are organized by stable ordinal assignment, preserving ABI shape across Windows releases.

## Dependencies
- Depends on matching project files in the vc11 solution and object files implementing the named symbols.
- Assumes consistency with the Windows DLL conventions described in `contrib/vstudio/readme.txt`.

## Integration points
- Publishes `zip.c` and unzip interfaces to DLL users on the vc11 toolchain.
- Publishes `crc32.c` APIs, including combination helpers used by downstream consumers.
- Contributes to cross-version Windows ABI continuity.

## Risks
- ABI drift between DEF files and source implementations is the principal maintenance hazard.
- Keeping contrib APIs in the same export surface as core zlib expands the compatibility matrix.
- Consumers relying on ordinals rather than names are especially sensitive to any accidental changes.

## Test/build signals
- The repeated export set relative to adjacent versions is itself a compatibility signal.
- Presence of ZIP64 and newer CRC APIs indicates the vc11 build targets a fairly complete modern zlib surface.
- No test commands are embedded; validation is through successful DLL build and import behavior.
