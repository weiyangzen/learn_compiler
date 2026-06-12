# Research: sources/linux/include/uapi/linux/romfs_fs.h

## Purpose
`romfs_fs.h` describes the on-disk ROMFS filesystem format exposed to userspace tooling. It defines the superblock and inode layouts, magic values, file type codes, and alignment rules used by image builders, parsers, and the kernel ROMFS driver.

## Important APIs/Data Structures
`struct romfs_super_block` contains the magic, full image size, checksum, and volume name field. `struct romfs_inode` records the next inode pointer with low file-type bits, spec info, size, checksum, and file name. Constants include `ROMFS_MAGIC`, `ROMBSIZE`, `ROMBSBITS`, `ROMFH_TYPE`, file-type values such as `ROMFH_DIR`, `ROMFH_REG`, `ROMFH_SYM`, block/character device and FIFO/socket types, `ROMFH_EXEC`, and the `ROMFH_SIZE`, `ROMFH_PAD`, and `ROMFH_MASK` alignment helpers.

## Control Flow
There is no function flow. A ROMFS reader validates the magic and checksum, walks inode headers using the `next` pointer after masking off type bits, interprets type flags, and locates file data after padded names. Image creation follows the same layout in reverse: write aligned headers and names, compute checksums, and chain entries through the encoded `next` fields.

## Dependencies
The header is self-contained apart from standard C integer layout assumptions. The ABI depends on ROMFS big-endian on-disk fields and 16-byte alignment conventions.

## Integration Points
It integrates kernel ROMFS mount code with boot image tooling, initramfs or embedded root filesystem generators, forensic parsers, and compatibility tests that inspect ROMFS images.

## Risks
The key risks are treating on-disk integers as host-endian, failing to mask file-type bits from the `next` field, and miscalculating name/data padding. Since ROMFS is often used in early boot or constrained systems, malformed image handling and checksum validation are important robustness points.

## Test/Build Signals
Signals include successful UAPI inclusion by filesystem tools, mounting known-good ROMFS images, rejecting bad magic or checksum images, and round-trip tests where generated images preserve inode type, executable flag, symlink/device metadata, and 16-byte alignment.

