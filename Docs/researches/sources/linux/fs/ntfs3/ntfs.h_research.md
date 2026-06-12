# Research: sources/linux/fs/ntfs3/ntfs.h

## Purpose
`ntfs.h` is the NTFS3 driver's central catalog of on-disk NTFS formats. It defines boot-sector, MFT record, attribute, index, security, reparse, EA, and filename layouts exactly as they appear on disk, plus small inline helpers for interpreting those layouts safely. The file is intentionally low-level: most consumers include it to parse or construct NTFS metadata buffers.

## Important APIs/Data Structures
- `CLST` is the logical/virtual cluster type, selected as 32-bit by default or 64-bit under `CONFIG_NTFS3_64BIT_CLUSTER`.
- Special LCN values distinguish real mappings from sparse, resident, compressed, EOF, and delayed-allocation states.
- `struct NTFS_BOOT` models the 512-byte boot sector and feeds mount-time geometry parsing.
- `struct MFT_REF`, `struct NTFS_RECORD_HEADER`, and `struct MFT_REC` define MFT references and record headers.
- `struct ATTRIB`, `struct ATTR_RESIDENT`, and `struct ATTR_NONRESIDENT` define common attribute headers, with helpers such as `attr_size()`, `attr_ondisk_size()`, `attr_name()`, `resident_data_ex()`, and `attr_run()`.
- Directory and index structures include `struct ATTR_FILE_NAME`, `struct NTFS_DE`, `struct INDEX_HDR`, `struct INDEX_BUFFER`, and `struct INDEX_ROOT`, with inline entry navigation helpers.
- Security, quota, object ID, reparse, and EA structures include `SECURITY_DESCRIPTOR_RELATIVE`, `ACL`, `SID`, `REPARSE_DATA_BUFFER`, `EA_INFO`, and `EA_FULL`.

## Control Flow
This header has no standalone runtime control flow, but it shapes control flow in implementation files. Parsers read raw bytes into these structures, validate sizes and offsets using inline helpers, and then branch on resident/nonresident attributes, index-entry flags, reparse tags, and NTFS version features. Static assertions catch ABI drift at build time.

## Dependencies
The file depends on kernel type, alignment, string, and build assertion headers, plus local `debug.h`. It does not call into external subsystems except through common helpers/macros such as `Add2Ptr`, `PtrOffset`, endian conversion, `ALIGN`, and `static_assert`.

## Integration Points
- `super.c` uses `NTFS_BOOT`, `VOLUME_INFO`, record sizes, and attribute constants during mount.
- `record.c` validates and mutates `MFT_REC` and `ATTRIB` data using these layouts.
- `run.c` interprets nonresident mapping-pair data referenced by `ATTR_NONRESIDENT`.
- `xattr.c` uses EA and security descriptor structures for xattr and ACL handling.
- Directory/index code outside this work item uses `NTFS_DE`, `INDEX_HDR`, and collation constants.

## Risks
- Structures mirror untrusted disk bytes, so any incorrect offset, size, or endian assumption can become memory corruption or silent metadata damage.
- Several helpers return direct pointers into raw buffers; callers must validate bounds before dereferencing.
- 32-bit `CLST` builds reject very large run mappings, so code must consistently honor `CONFIG_NTFS3_64BIT_CLUSTER`.
- Reparse and security formats have many compatibility cases; accepting malformed tags or descriptors can expose invalid metadata to higher layers.

## Test/Build Signals
- Build-time `static_assert` checks are strong signals for layout compatibility.
- Runtime mount tests should exercise boot parsing, MFT record parsing, resident and nonresident attributes, indexes, EAs, ACLs, and reparse points.
- Large-volume tests are needed for the 32-bit/64-bit cluster boundary.
- Fuzzing malformed MFT/index/EA/reparse buffers is especially relevant because these definitions are used to parse disk input.
