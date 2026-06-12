# Research: sources/linux/fs/ntfs/iomap.h

## Purpose

`iomap.h` declares the NTFS iomap operation tables and the direct-I/O zeroing helper used by NTFS file-data paths. It is the public header that lets other NTFS modules bind VFS operations to the implementations in `iomap.c`.

## Important APIs/Data Structures

- Declares `extern const struct iomap_ops` objects for:
  - `ntfs_write_iomap_ops`
  - `ntfs_read_iomap_ops`
  - `ntfs_seek_iomap_ops`
  - `ntfs_page_mkwrite_iomap_ops`
  - `ntfs_dio_iomap_ops`
- Declares `extern const struct iomap_writeback_ops ntfs_writeback_ops`.
- Declares `extern const struct iomap_write_ops ntfs_iomap_folio_ops`.
- Declares `int ntfs_dio_zero_range(struct inode *inode, loff_t offset, loff_t length)`.

## Control Flow

This file has no runtime control flow. Its declarations support this integration sequence:

1. NTFS file/address-space operation setup includes this header.
2. The caller selects a mode-specific operation table: read, write, seek, page-mkwrite, direct I/O, or writeback.
3. The VFS/iomap layer calls the corresponding function pointers implemented in `iomap.c`.
4. Direct I/O users can call `ntfs_dio_zero_range()` when sector-aligned physical zeroout is required.

## Dependencies

- Includes Linux page cache and iomap headers: `<linux/pagemap.h>` and `<linux/iomap.h>`.
- Includes NTFS volume and inode declarations from `volume.h` and `inode.h`.
- Depends on `struct inode`, `loff_t`, `struct iomap_ops`, `struct iomap_writeback_ops`, and `struct iomap_write_ops`.

## Integration Points

- `iomap.c` defines every symbol declared here.
- NTFS file operation setup can attach these operation tables to buffered I/O, direct I/O, mmap fault handling, seek, zeroing, and writeback paths.
- Because it includes `inode.h`, users of this header also receive access to `NTFS_I()` and inode state helpers needed by nearby call sites.

## Risks

- The header is small but tightly coupled to Linux iomap API types; kernel API changes can break all NTFS I/O table declarations at compile time.
- Exporting multiple mode-specific `iomap_ops` objects makes it important that callers choose the correct table for the operation semantics, especially seek versus read and page-mkwrite versus ordinary buffered write.
- `ntfs_dio_zero_range()` has alignment requirements in the implementation; callers should not assume arbitrary byte-range zeroing.

## Test/Build Signals

- Build should fail if any operation table is renamed, has the wrong type, or is not defined by `iomap.c`.
- Runtime signals are indirect: successful NTFS file read/write, seek, mmap write fault, direct I/O, zero-range, and writeback paths confirm that consumers selected the correct declared tables.
