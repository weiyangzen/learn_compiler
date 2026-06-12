# Research: sources/linux/include/linux/qnx6_fs.h

## Purpose
This header defines on-disk QNX6 filesystem structures and constants used by the Linux QNX6 filesystem driver.

## Important APIs/data structures
Constants define root inode number, file status values, superblock/bootblock/directory/inode sizes, direct-pointer count, indirect levels, filename limits, and the Audi MMI mount option. On-disk structures include `qnx6_inode_entry`, `qnx6_dir_entry`, `qnx6_long_dir_entry`, `qnx6_long_filename`, `qnx6_root_node`, `qnx6_super_block`, and `qnx6_mmi_super_block`.

## Control flow
The header itself has no executable code. Filesystem mount and lookup logic reads a superblock variant, follows root nodes for inode, bitmap, long filename, and unknown trees, then interprets inode and directory entries according to these packed semantic layouts.

## Dependencies
It includes Linux types and magic definitions. The on-disk fields use filesystem-endian types such as `__fs16`, `__fs32`, and `__fs64`, so consumers must handle byte order through the filesystem helpers.

## Integration points
The QNX6 filesystem driver uses these definitions during mount probing, superblock validation, inode decoding, directory iteration, and long filename lookup. The MMI-specific superblock layout supports a variant filesystem image.

## Risks
The structures model fixed on-disk ABI; accidental padding assumptions or incorrect endian conversion can break image parsing. Long filename entries store the name out of line, so consumers must validate inode references and checksums before trusting long names.

## Test/build signals
Build coverage should compile the QNX6 filesystem driver. Runtime signals include mounting normal and Audi MMI QNX6 images, listing short and long filenames, reading inode metadata, and rejecting invalid superblocks or malformed long filename records.
