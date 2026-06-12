# Research: sources/gcc/zlib/contrib/minizip/mztools.h

## Purpose
- This header declares the auxiliary MiniZip repair API implemented in `mztools.c`.
- It exists so applications can opt into ZIP repair support without pulling repair-specific declarations into the core unzip header.

## Important APIs/Data Structures
- The public API is `unzRepair`, which takes an input archive path, output archive path, temporary central-directory path, and optional counters for recovered entries and bytes.
- The header depends on `zlib.h` and `unzip.h` for the exported calling convention and status code types.

## Control Flow
- There is no executable control flow in the header; it is a thin declaration wrapper with an `extern "C"` block for C++ callers.

## Dependencies
- The direct dependencies are `zlib.h` and `unzip.h`, which provide `ZEXPORT`, `uLong`, and the broader MiniZip unzip vocabulary.

## Integration Points
- This header is the public entry point for code that wants to call the repair path without touching `mztools.c` internals.

## Risks
- Because the interface is tiny, the main risk is mismatch between caller expectations and the limited repair semantics in `mztools.c`, especially for large or unusual archives.

## Test/Build Signals
- The header's single exported function makes the intended surface area very clear: repair support is optional and deliberately separated from the main unzip API.
