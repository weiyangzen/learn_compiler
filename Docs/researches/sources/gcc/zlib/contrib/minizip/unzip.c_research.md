# Research: sources/gcc/zlib/contrib/minizip/unzip.c

## Purpose
- This file is the core MiniZip unzip engine. It parses central-directory structures, exposes archive navigation APIs, opens individual entries, and streams their compressed data through zlib or optional BZip2 decompression.
- It is the main implementation behind the public contract in `unzip.h` and underpins both the `miniunz` demo and any embedded MiniZip unzip consumer.

## Important APIs/Data Structures
- Public entry points include archive lifecycle functions (`unzOpen*`, `unzClose`), navigation functions (`unzGoToFirstFile`, `unzGoToNextFile`, `unzLocateFile`, `unzGetFilePos*`, `unzSetOffset*`), metadata queries (`unzGetGlobalInfo*`, `unzGetCurrentFileInfo*`, `unzGetGlobalComment`, `unzGetLocalExtrafield`), and streaming functions (`unzOpenCurrentFile*`, `unzReadCurrentFile`, `unztell*`, `unzeof`, `unzCloseCurrentFile`).
- Key internal state structures are `unz64_s`, which represents an open archive, `unz_file_info64_internal`, which tracks the current entry's local-header offset, and `file_in_zip64_read_info_s`, which stores the active per-entry decompression state.
- Supporting local helpers such as `unz64local_SearchCentralDir`, `unz64local_SearchCentralDir64`, `unz64local_GetCurrentFileInfoInternal`, and `unz64local_CheckCurrentFileCoherencyHeader` implement the low-level ZIP parsing contract.

## Control Flow
- Archive open starts in `unzOpenInternal`: it fills or adopts a file callback table, opens the archive stream, finds either the Zip64 locator or the classic end-of-central-directory record, validates central-directory bounds, and initializes the first current-file record.
- Metadata and navigation functions repeatedly reuse `unz64local_GetCurrentFileInfoInternal`, which seeks to the current central-directory slot, parses the fixed header, resolves Zip64 extra fields when sentinel values are present, and optionally copies out name, extra, or comment data.
- Per-entry reading begins with `unzOpenCurrentFile3`, which validates the local header, allocates the read buffer, initializes inflate or optional BZip2 state, and sets up remaining compressed/uncompressed byte counts. `unzReadCurrentFile` then refills compressed bytes through the callback layer, optionally decrypts them, decompresses or copies them into the caller buffer, updates CRC and stream totals, and stops on EOF or format errors. `unzCloseCurrentFile` validates the final CRC and tears down the decompressor state.

## Dependencies
- The file depends heavily on `ioapi.h` callback tables, zlib inflate support, and the public data structures declared in `unzip.h`.
- Optional BZip2 support is gated by `HAVE_BZIP2`, and legacy PKWARE decryption support is gated by `NOUNCRYPT`; in this snapshot `NOUNCRYPT` is force-defined near the top, which means decryption code is effectively disabled by default unless that section is edited or compiled differently.
- It also assumes non-spanned archives: the open path rejects nonzero disk numbers in both Zip64 and classic central-directory records.

## Integration Points
- This implementation is the engine behind the `miniunz` demo and any other application that calls the public APIs in `unzip.h`.
- Its use of `zlib_filefunc64_32_def` is the main bridge to `ioapi.c` and `iowin32.c`, letting callers read ZIP data from stdio, Win32 HANDLEs, or custom storage systems.
- The helper `unzGetCurrentFileZStreamPos64` exists specifically for GDAL-style integrations that need to know the compressed-stream position inside the archive.

## Risks
- The code has a large state surface and many format-specific corner cases, including Zip64 sentinels, local-header coherence checks, CRC validation, optional decompressor paths, and sliding positions inside extra fields.
- Compile-time feature gating can change behavior substantially. In particular, encryption support being disabled by default in this file means callers can see password-oriented APIs in headers while the implementation omits the actual decrypt path.
- The parser does not support spanning/multi-disk ZIP archives, so inputs using those features fail even if the rest of the ZIP format is valid.

## Test/Build Signals
- This file is the strongest runtime signal source in the MiniZip subset because virtually every unzip path, from archive open to entry read and CRC validation, passes through it.
- The `miniunz` demo and the simple `Makefile` smoke test both exercise this implementation indirectly by opening, listing, extracting, and comparing a round-tripped archive.
