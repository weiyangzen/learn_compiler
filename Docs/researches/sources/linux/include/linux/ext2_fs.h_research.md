# Research: sources/linux/include/linux/ext2_fs.h

## Purpose
Defines a minimal ext2 on-disk superblock inspection interface and basic ext2 constants.

## Important APIs/Data Structures
Constants include `EXT2_NAME_LEN`, `EXT2_LINK_MAX`, and offsets for magic, block count, and block size fields. `ext2_image_size(void *ext2_sb)` validates the magic and computes image size in bytes from on-disk block count and block-size shift.

## Control Flow
Callers pass a pointer to an ext2 superblock image. The helper checks `EXT2_SUPER_MAGIC` at the fixed offset and returns zero for non-ext2 data; otherwise it left-shifts block count by the stored block-size exponent.

## Dependencies
Includes `linux/types.h` and `linux/magic.h`; uses little-endian conversion helpers from the kernel include environment.

## Integration Points
Used by code that needs lightweight ext2 image size detection without full filesystem mounting.

## Risks
The helper assumes the input buffer is large enough for fixed offsets and properly contains little-endian ext2 superblock fields. Invalid block-size exponents could produce nonsensical sizes if callers do not further validate.

## Test/Build Signals
Signals include image-size tests with valid ext2 superblocks, bad magic inputs, unusual block sizes, and endian/sparse checks around unaligned field access.
