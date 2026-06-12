# Research: sources/gcc/zlib/contrib/minizip/zip.c

## Purpose
Implements MiniZip's ZIP archive writer, including archive creation, appending to existing archives, per-entry compression, optional traditional ZIP encryption, central directory buffering, and ZIP64 end-record handling. This is the concrete implementation behind the public APIs declared in `zip.h`.

## Important APIs/data structures
- `zip64_internal`: archive-wide state, including file callbacks, output stream handle, buffered central directory blocks, current-entry state, and offsets used for self-extracting archives or append mode.
- `curfile64_info`: per-entry write state with `z_stream`, optional `bz_stream`, CRC32 accumulator, local header position, central header buffer, ZIP64 bookkeeping, and encryption keys.
- `linkedlist_data` plus `linkedlist_datablock_internal`: append-only in-memory storage for central directory data before `zipClose()`.
- Public entry points: `zipOpen*()`, `zipOpenNewFileInZip*()`, `zipWriteInFileInZip()`, `zipCloseFileInZip*()`, `zipClose()`, `zipRemoveExtraInfoBlock()`.
- Helper routines for ZIP encoding/decoding: `zip64local_putValue()`, `zip64local_getShort()/getLong()/getLong64()`, `zip64local_SearchCentralDir*()`, `Write_LocalFileHeader()`, `Write_*EndOfCentralDirectory*()`.

## Control flow
- Archive open starts in `zipOpen3()`: initialize file callbacks, open the destination stream in create/append mode, initialize linked-list state, and optionally call `LoadCentralDirectoryRecord()` when appending to an existing ZIP.
- `LoadCentralDirectoryRecord()` searches backwards for ZIP64 or classic EOCD, validates disk counts, reads central directory metadata, caches the existing central directory in memory blocks, and records offset adjustments for SFX stubs.
- Entry creation funnels through `zipOpenNewFileInZip4_64()`: validate parameters, close an already-open entry if needed, compute DOS timestamp, prepare the in-memory central header, emit the local file header, then initialize deflate or bzip2 state and optional encryption header.
- `zipWriteInFileInZip()` updates CRC32, then either compresses with `deflate()` or bzip2, or copies raw/stored bytes, flushing `buffered_data` through `zip64FlushWriteBuffer()` whenever the output staging buffer fills.
- `zipCloseFileInZipRaw64()` finishes compression, flushes remaining buffered bytes, finalizes stream state, patches CRC and sizes into the local header and central header, injects ZIP64 extra fields when 32-bit fields overflow, and appends the completed central-header record to the in-memory central directory list.
- Final archive close in `zipClose()` writes all cached central directory blocks, emits ZIP64 EOCD records if entry count or offsets exceed classic limits, emits the classic EOCD and global comment, then closes the file and frees archive memory.

## Dependencies
- Core zlib APIs via `zlib.h`: `deflateInit2()`, `deflate()`, `deflateEnd()`, `crc32()`, constants like `Z_DEFLATED`, `MAX_WBITS`, `Z_DEFAULT_STRATEGY`.
- MiniZip API definitions from `zip.h` and file abstraction callbacks from `ioapi.h` through `zlib_filefunc64_32_def`.
- Optional traditional ZIP crypto through `crypt.h` when `NOCRYPT` is not defined.
- Optional bzip2 compression through `bzlib.h` when `HAVE_BZIP2` is enabled.
- C runtime for memory, string, time, and stdio-related support.

## Integration points
- This file is the implementation for the ABI exposed by `sources/gcc/zlib/contrib/minizip/zip.h`.
- Visual Studio DEF files in `contrib/vstudio/.../zlibvc.def` export many of these functions from the Windows DLL build.
- Uses zlib's CRC implementation from `crc32.c` through the public `crc32()` API and optional `get_crc_table()` for encryption support.
- Append mode interoperates with pre-existing ZIP archives by parsing end-of-central-directory records and preserving cached central directory content.

## Risks
- `fixed()`-style one-time initialization is not the issue here; instead append-mode parsing and central-directory patching are the main correctness risk, especially around ZIP64 thresholds and SFX offset adjustments.
- Traditional encryption support is legacy ZIP crypto, not modern authenticated encryption.
- The file assumes non-spanned archives; disk-number validation explicitly rejects multi-disk ZIPs.
- `zipRemoveExtraInfoBlock()` walks untrusted extra-field blobs with minimal structural validation, so malformed lengths can cause incorrect traversal if upstream callers do not sanitize input.
- Bzip2 support is compile-time optional; code paths differ materially and can drift if not regularly exercised.

## Test/build signals
- No dedicated test file for `zip.c` is in the assigned subset, but build/export signals appear in the Visual Studio DEF files that list `zipOpen*`, `zipWriteInFileInZip`, `zipClose*`, and ZIP64 variants as public DLL symbols.
- The code contains compatibility layers for 32-bit and 64-bit file callbacks and explicit append-mode handling, which indicates it is expected to build across multiple Windows and Unix-like targets.
- Absence of direct unit tests in this subset means confidence comes mostly from integration with MiniZip/unzip consumers and successful DLL/export builds.
