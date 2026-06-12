# Research: sources/gcc/zlib/contrib/vstudio/readme.txt

## Purpose
Explains how to build zlib and minizip DLL projects with several Microsoft Visual C++ versions, clarifies the calling-convention split between `zlibwapi.dll` and the official `zlib1.dll`, and notes compatibility expectations for Windows consumers.

## Important APIs/data structures
- Build entry points: `contrib\\vstudio\\vc9\\zlibvc.sln`, `vc10`, `vc11`, `vc12`, `vc14`, and `vc143` solution files.
- Important macro: `ZLIB_WINAPI`, required when consuming `zlibwapi.dll`.
- Names the produced DLLs: `zlibwapi.dll`, historical `zlib.dll`, and official `zlib1.dll`.
- States that the Windows DLL exports include minizip functionality in addition to core zlib APIs.

## Control flow
- The document is structured as versioned build instructions followed by an `Important` section and additional compatibility notes.
- For each Visual Studio version, the workflow is: unpack zlib with contrib files, open the matching solution, or run the specified build command where provided.
- The explanatory sections then distinguish WINAPI-export builds from CDECL-export builds and warn against defining `ZLIB_DLL` here.

## Dependencies
- Depends on corresponding Visual Studio solution/project files in the versioned subdirectories.
- Assumes Windows development with Microsoft Visual C++ and the included contrib tree.
- Interacts conceptually with the version-specific `.def` export files that define the DLL ABI.

## Integration points
- Connects the versioned `zlibvc.def` export lists with the actual Windows IDE build flow.
- Documents how MiniZip functions from `zip.c` and unzip counterparts become part of the Windows DLL build.
- Guides downstream Windows applications on required compile-time ABI macros.

## Risks
- The text mixes historical and current guidance; the 2022 section refers to `vc143`, while the assigned file list includes `vc17`, so directory naming can confuse maintainers.
- DLL naming and calling convention mismatches are a real interoperability risk for consumers.
- The referenced binary download site is informational, but relying on prebuilt binaries can hide local build configuration differences.

## Test/build signals
- Strong build signal: explicit solution names per Visual Studio release.
- ABI signal: the note about `ZLIB_WINAPI` and DLL naming clarifies how clients must compile to match exported symbols.
- No runtime tests are described; the document is build-and-consumption guidance only.
