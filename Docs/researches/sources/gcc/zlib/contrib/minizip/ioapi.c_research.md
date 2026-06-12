# Research: sources/gcc/zlib/contrib/minizip/ioapi.c

## Purpose
- This file implements the default stdio-based file callback layer used by MiniZip's zip and unzip engines.
- It abstracts open/read/write/tell/seek/close/error operations behind zlib-style callback tables so MiniZip can swap in alternative back-ends such as the Windows HANDLE implementation.

## Important APIs/Data Structures
- Public helpers include `fill_fopen_filefunc`, `fill_fopen64_filefunc`, `fill_zlib_filefunc64_32_def_from_filefunc32`, `call_zopen64`, `call_zseek64`, and `call_ztell64`.
- The main data structures come from `ioapi.h`: `zlib_filefunc_def`, `zlib_filefunc64_def`, and `zlib_filefunc64_32_def`.
- Internal callback implementations such as `fopen_file_func`, `fopen64_file_func`, `fread_file_func`, and `fseek64_file_func` provide the default concrete behavior.

## Control Flow
- The compatibility wrappers first decide whether a real 64-bit callback is present; if not, they fall back to the 32-bit callback table and reject offsets that would truncate.
- The stdio callback functions translate MiniZip's open/seek mode flags into `fopen`, `fread`, `fwrite`, `ftell`, `fseek`, `ftello64`, and `fseeko64` operations.
- The two `fill_*` routines populate callback tables with those functions so callers can hand a complete I/O vtable to `zip.c` or `unzip.c`.

## Dependencies
- The file depends on platform-specific macro selection from `ioapi.h` to decide whether `fopen64`/`ftello64`/`fseeko64` should map to real 64-bit APIs or ordinary stdio calls.
- It assumes zlib types and conventions from `zlib.h`, especially `voidpf`, `uLong`, `z_off64_t`, and the callback signatures.

## Integration Points
- This is the default back-end used whenever MiniZip callers do not provide a custom file function table.
- It also acts as the glue between old 32-bit callback users and the newer 64-bit interfaces, which is important because `unzip.c` and `zip.c` operate on the combined `zlib_filefunc64_32_def` form internally.

## Risks
- The fallback path from 64-bit to 32-bit callbacks can fail at runtime when offsets exceed 32-bit range, which is correct behavior but still a compatibility trap for older integrations.
- The code relies on platform macros for large-file support; if those macros are wrong for a target, large archives can compile but misbehave.

## Test/Build Signals
- Build signals are mostly compile-time: successful resolution of the `fopen64`/`ftello64`/`fseeko64` macros indicates the chosen platform path is coherent.
- Runtime confidence comes from higher-level MiniZip operations succeeding on ordinary and large files through the default callback tables.
