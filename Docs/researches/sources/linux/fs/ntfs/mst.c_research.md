# Research: sources/linux/fs/ntfs/mst.c

## Purpose
`mst.c` implements NTFS multi sector transfer protection. It applies and removes update sequence array fixups around disk I/O so torn sector writes can be detected for protected records such as MFT and index records.

## Important APIs/Data Structures
- `post_read_mst_fixup(struct ntfs_record *b, u32 size)` validates sector-end update sequence numbers and restores original sector tail words after reading.
- `pre_write_mst_fixup(struct ntfs_record *b, u32 size)` increments the update sequence number, saves each protected sector tail into the update sequence array, and writes the USN into each sector tail before disk write.
- `post_write_mst_fixup(struct ntfs_record *b)` restores in-memory sector tails after a pre-write fixup without performing validation.

The central data structure is `struct ntfs_record`, especially `magic`, `usa_ofs`, and `usa_count`. Error logging casts records to `struct mft_record` to include MFT-specific context.

## Control Flow
Post-read fixup computes the update sequence array offset and count, treats invalid protection metadata as "not protected", compares every protected sector tail against the stored USN, marks the record magic as `BAAD` on mismatch, then restores original tail words from the update sequence array.

Pre-write fixup rejects null, `BAAD`, and hole records, validates size/alignment/USA coverage, increments the USN while skipping zero and `0xffff`, stores old sector tail words in the update sequence array, and overwrites sector tails with the new USN. Post-write fixup assumes pre-write succeeded and simply restores the saved tail words.

## Dependencies
The file includes `ntfs.h` for record magic helpers, endian conversion, constants such as `NTFS_BLOCK_SIZE`, and prototypes. It uses Linux ratelimited logging for incomplete transfer diagnostics.

## Integration Points
`mft.c` calls `post_read_mst_fixup()` when mapping MFT records, `pre_write_mst_fixup()` before direct MFT writes and record formatting, and `post_write_mst_fixup()` is available for paths that need to restore in-memory records after protected writes. Index/MFT code elsewhere can share the same generic `struct ntfs_record` API.

## Risks
The deliberate asymmetry is important: invalid USA metadata is success for post-read but failure for pre-write. Callers must not assume post-read success means a protected record was present. A failed post-read fixup overwrites magic with `BAAD` in memory; downstream validators must treat this as corruption. Size and USA count must match 512-byte sector protection, or pre-write refuses to modify the record.

## Test/Build Signals
Build signals are endian-clean compilation and valid prototypes in `ntfs.h`. Runtime signals include successful MFT record validation after reads, chkdsk-clean writes, and ratelimited errors when deliberately corrupting sector tail USNs. Tests should cover valid fixups, invalid USA headers, USN wraparound, and torn-write detection.
