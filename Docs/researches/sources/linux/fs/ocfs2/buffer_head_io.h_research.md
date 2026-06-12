# Research: sources/linux/fs/ocfs2/buffer_head_io.h

## Purpose
This header declares OCFS2 metadata buffer-head I/O helpers and flags. It is the public interface for synchronous metadata block reads/writes, validated cached reads, superblock writes, and a one-block convenience wrapper.

## Important APIs and Data Structures
`ocfs2_write_block()` writes one metadata buffer associated with a caching object. `ocfs2_read_blocks_sync()` reads raw blocks synchronously. `ocfs2_read_blocks()` reads one or more cached metadata buffers with optional validation. `ocfs2_write_super_or_backup()` writes the primary or backup superblock. Flags include `OCFS2_BH_IGNORE_CACHE` to force disk I/O and `OCFS2_BH_READAHEAD` to submit readahead. `ocfs2_read_block()` wraps `ocfs2_read_blocks()` for a single buffer.

## Control Flow
Callers pass a caching object, logical block number, count, buffer-head array, flags, and optional validation callback. If the validation callback is non-null, the implementation validates only buffers newly read from disk. The inline wrapper rejects a null `bh` output pointer and otherwise delegates to the multi-block reader.

## Dependencies
The header depends on Linux buffer-head definitions and OCFS2 forward-declared types such as `struct ocfs2_super` and `struct ocfs2_caching_info`. Implementations rely on metadata-cache, blockcheck, and buffer-head I/O code.

## Integration Points
Most OCFS2 metadata loading paths include this header to read dinodes, extent blocks, directory blocks, system-file blocks, and superblock data. Validation callbacks connect structure-specific sanity checks with shared disk-I/O mechanics.

## Risks
`OCFS2_BH_READAHEAD` and `OCFS2_BH_IGNORE_CACHE` are mutually exclusive in implementation. Callers must manage buffer-head ownership according to the all-null or all-non-null array convention documented in the implementation. Validation callbacks must be safe for freshly read disk-format data.

## Test and Build Signals
Build signals are successful inclusion by OCFS2 metadata modules. Runtime signals include correct single-block wrapper behavior, cache-bypassing reads when requested, readahead that does not synchronously fail normal callers, and superblock writes accepted only for valid superblock locations.
