# Research: sources/linux/fs/ntfs/compress.c

## Purpose
`compress.c` handles NTFS compressed attribute I/O. It allocates a shared decompression buffer, reads compressed blocks into page cache pages, implements NTFS LZNT1-like decompression, compresses write-side compression blocks, updates runlists/mapping pairs, and writes compressed or uncompressed block data to disk.

## Important APIs/data structures
- `allocate_compression_buffers()` and `free_compression_buffers()` manage the global `ntfs_compression_buffer`.
- `ntfs_read_compressed_block(struct folio *folio)` is the read path for compressed unnamed `$DATA`.
- `ntfs_compress_write(struct ntfs_inode *ni, loff_t pos, size_t count, struct iov_iter *from)` is the write path for compressed data.
- Internal helpers include `ntfs_decompress`, `zero_partial_compressed_page`, `handle_bounds_compressed_page`, `ntfs_hash`, `ntfs_best_match`, `ntfs_skip_position`, `ntfs_compress_block`, and `ntfs_write_cb`.
- `struct compress_context` holds match-finder state: input buffer, hash heads, previous chain links, current match size/offset, and maximum encodable match size.
- Constants define NTFS symbol/phrase tokens, 4 KiB sub-block size, compressed sub-block flags, and a 64 KiB maximum compression block buffer.

## Control flow
- Read side identifies the compression block(s) overlapping the requested folio, grabs or skips destination pages, reads physical clusters through the attribute runlist into the shared buffer, and then handles sparse, uncompressed, or compressed compression blocks.
- `ntfs_decompress` parses sub-block headers, tags, symbol tokens, and phrase tokens. It fills destination pages, zeros data beyond initialized size, marks pages uptodate, and unlocks/releases pages after dropping the compression buffer mutex.
- If a runlist fragment is unmapped during read, `ntfs_read_compressed_block` drops/reacquires runlist state by calling `ntfs_map_runlist` and retrying once.
- Write side expands compressed allocation if needed, reads the full compression block from page cache, copies user data into the affected pages, and calls `ntfs_write_cb`.
- `ntfs_write_cb` vmaps input pages, compresses each 4 KiB sub-block, detects all-zero blocks, decides whether compressed output is worthwhile, punches the old compression-block allocation, allocates new clusters, merges the runlist, updates mapping pairs, and writes the resulting pages by BIO.

## Dependencies
- Includes Linux FS, block, vmalloc, and slab headers plus `attrib.h`, `inode.h`, `debug.h`, `ntfs.h`, `lcnalloc.h`, and `mft.h`.
- Depends on runlist mapping/merge helpers, cluster allocation/free, block-device mapping reads, BIO writes, page/folio cache helpers, `iov_iter` copying, VFS inode sizes, NTFS dirty flags, and mapping-pair updates.

## Integration points
- The compressed address-space read operation should call `ntfs_read_compressed_block` for compressed nonresident unnamed data streams.
- Compressed write flows through `ntfs_compress_write`, which in turn uses `attrib.c` for growth, hole punching, and metadata synchronization.
- Compression state initialized by `ntfs_attr_open` determines `ni->itype.compressed.block_size`, cluster count, and flags consumed here.

## Risks
- The global compression buffer serializes compressed reads with `ntfs_cb_lock`; long decompression or I/O under this lock can limit concurrency.
- `ntfs_decompress` requires `PAGE_SIZE >= 4096` and relies on mapped page addresses already being established by the caller.
- Error handling around compressed reads must unlock and release only pages still owned in the local `pages[]` array; page lifetime mistakes can corrupt cache state.
- Write-side compression has multiple metadata steps: punch old allocation, allocate clusters, merge runlist, update mapping pairs, then write BIOs. Failures after partial updates can leave metadata/data mismatch.
- `ntfs_compress_block` returns an unsigned size but uses `-ENOMEM` on allocation failure, which becomes a large unsigned value and is treated as compression failure by callers rather than a direct errno.
- All-zero compressed blocks are represented by no disk allocation after punching; this depends on runlist and mapping-pair updates preserving sparse semantics.

## Test/build signals
- Build should verify compatibility with folio/page APIs, BIO APIs, and vmalloc/vmap calls.
- Tests should cover sparse, uncompressed, compressed, corrupt-stream, and EOF-inside-block reads; write tests should cover all-zero blocks, incompressible data fallback, partially overwritten compression blocks, allocation failure rollback, and mapping-pair update failures.
- Fuzzing compressed sub-block token streams would be valuable because malformed phrase offsets and lengths drive most overflow/error branches.
