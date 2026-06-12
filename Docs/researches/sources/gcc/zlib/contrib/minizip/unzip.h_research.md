# Research: sources/gcc/zlib/contrib/minizip/unzip.h

## Purpose
- This header declares the public MiniZip unzip API for archive opening, enumeration, metadata inspection, entry streaming, and archive-position management.
- It is the consumer-facing contract that `unzip.c` implements and that demos such as `miniunz.c` rely on.

## Important APIs/Data Structures
- Core opaque/archive types are `unzFile`, `unz_global_info64`, `unz_global_info`, `unz_file_info64`, `unz_file_info`, `unz_file_pos`, and `unz64_file_pos`.
- The public API includes `unzOpen*`, `unzClose`, `unzGetGlobalInfo*`, `unzGetGlobalComment`, `unzGoToFirstFile`, `unzGoToNextFile`, `unzLocateFile`, `unzGetCurrentFileInfo*`, `unzOpenCurrentFile*`, `unzReadCurrentFile`, `unztell*`, `unzeof`, `unzGetLocalExtrafield`, `unzCloseCurrentFile`, `unzGetOffset*`, and `unzSetOffset*`.
- It also defines status codes such as `UNZ_OK`, `UNZ_END_OF_LIST_OF_FILE`, `UNZ_BADZIPFILE`, `UNZ_INTERNALERROR`, and `UNZ_CRCERROR`, plus `Z_BZIP2ED` for the BZip2 compression method number.

## Control Flow
- The header presents the API in the same lifecycle order a caller uses it: open an archive, query global info, navigate entries, inspect current-entry metadata, stream the current entry, and optionally save/restore positions.
- Its block comments also document key behavioral assumptions such as case-sensitivity modes in `unzLocateFile` and the need to close opened current files before closing the archive.

## Dependencies
- It depends on `zlib.h` and `ioapi.h`, and conditionally on `bzlib.h` when `HAVE_BZIP2` is enabled.
- Type aliases and function signatures are built around zlib's `voidp`, `z_off_t`, `uLong`, `ZPOS64_T`, and `ZEXPORT` conventions.

## Integration Points
- This header is consumed directly by `miniunz.c`, `mztools.h`, and any external program embedding MiniZip unzip functionality.
- Its I/O callback-aware open functions (`unzOpen2` and `unzOpen2_64`) are the public seam between archive parsing and the pluggable file back-ends declared in `ioapi.h` or `iowin32.h`.

## Risks
- The API preserves both 32-bit and 64-bit forms for compatibility, which means consumers can still truncate data if they choose the older structures on large archives.
- Because optional features like BZip2 or decryption are compile-time controlled in the implementation, the header alone does not guarantee every declared capability is active in a given build.

## Test/Build Signals
- The header's large API surface and detailed comments are the main public design signal for MiniZip unzip consumers.
- Successful builds of `miniunz.c` or other callers against this header are the first compile-time confirmation that the unzip contract remains intact.
