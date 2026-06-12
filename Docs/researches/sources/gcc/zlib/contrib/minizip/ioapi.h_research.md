# Research: sources/gcc/zlib/contrib/minizip/ioapi.h

## Purpose
- This header defines MiniZip's portable file-I/O abstraction, including both 32-bit and 64-bit callback signatures and helper macros.
- It exists so the zip and unzip engines can read archives through either stdio, Win32 HANDLEs, or a caller-supplied storage back-end without changing their core logic.

## Important APIs/Data Structures
- Important types are `ZPOS64_T`, `zlib_filefunc_def`, `zlib_filefunc64_def`, and `zlib_filefunc64_32_def`.
- The header defines the callback typedefs for open/read/write/tell/seek/close/error operations and macros such as `ZREAD64`, `ZWRITE64`, `ZOPEN64`, `ZTELL64`, and `ZSEEK64`.
- It also declares the factory/helper routines `fill_fopen_filefunc`, `fill_fopen64_filefunc`, `call_zopen64`, `call_zseek64`, `call_ztell64`, and `fill_zlib_filefunc64_32_def_from_filefunc32`.

## Control Flow
- Most of the file is conditional type and macro selection: first it enables large-file feature macros on non-Windows platforms, then chooses platform-appropriate definitions for `fopen64`, `ftello64`, and `fseeko64`.
- After the compatibility setup it declares the callback tables and convenience macros that the rest of MiniZip uses to issue file operations indirectly.

## Dependencies
- The header depends on `stdio.h`, `stdlib.h`, and `zlib.h`, and optionally on `stdint.h` or a custom `mz64conf.h` to define a 64-bit file-position type.
- Its behavior is shaped by build macros such as `USE_FILE32API`, `MINIZIP_FOPEN_NO_64`, `HAS_STDINT_H`, and Microsoft compiler version checks.

## Integration Points
- Every higher-level MiniZip source that needs archive I/O includes this header directly or indirectly, making it a foundational contract for the listed `ioapi.c`, `iowin32.c`, and `unzip.c` sources.
- The combined `zlib_filefunc64_32_def` type is especially important because `unzip.c` stores that exact structure inside its main archive state object.

## Risks
- Because platform detection lives in macros, misconfigured builds can silently get the wrong large-file behavior or the wrong function signatures.
- Public exposure of both 32-bit and 64-bit callback APIs creates compatibility pressure: maintainers have to preserve the bridge layer even when the core prefers 64-bit positions.

## Test/Build Signals
- The strongest build signal is whether the chosen `ZPOS64_T` path and `fopen64` macro path compile cleanly on the target platform.
- The header's macro-heavy design also signals that MiniZip expects downstream embedders to customize I/O behavior rather than hard-code filesystem assumptions.
