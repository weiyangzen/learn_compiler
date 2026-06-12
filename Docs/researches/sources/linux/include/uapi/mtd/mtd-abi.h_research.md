# Research: sources/linux/include/uapi/mtd/mtd-abi.h

## Purpose
Defines the primary MTD character-device ABI for user space. It covers flash geometry queries, erase/read/write/OOB access, lock state, OTP handling, ECC reporting, bad-block operations, and raw/OTP file modes.

## Important APIs/Data Structures
- `MEMGETINFO`, `MEMERASE`, `MEMERASE64`, `MEMREAD`, `MEMWRITE`, `MEMREADOOB`, `MEMWRITEOOB`, `MEMGETBADBLOCK`, `MEMSETBADBLOCK`, `MEMLOCK`, `MEMUNLOCK`, and OTP ioctls are the main commands.
- `struct mtd_info_user`, `erase_info_user`, `erase_info_user64`, `mtd_oob_buf`, `mtd_oob_buf64`, `mtd_write_req`, `mtd_read_req`, `mtd_read_req_ecc_stats`, `region_info_user`, and `otp_info` are the core payloads.
- Device type and capability macros such as `MTD_NANDFLASH`, `MTD_MLCNANDFLASH`, `MTD_WRITEABLE`, and `MTD_CAP_NANDFLASH` classify devices.
- `enum mtd_file_modes` and operation modes `MTD_OPS_PLACE_OOB`, `MTD_OPS_AUTO_OOB`, and `MTD_OPS_RAW` control read/write interpretation.

## Control Flow
- Tools usually query `MEMGETINFO`, align operations to `erasesize` and `writesize`, erase with `MEMERASE*`, then read or write using the appropriate data/OOB ioctl.
- NAND-aware flows check bad blocks before erase/write, may use raw mode for bootloader/ECC tooling, and inspect `ecc_stats` after `MEMREAD`.
- OTP operations select factory or user OTP mode, query regions, optionally lock, and should return to normal mode when done.

## Dependencies
- Includes `<linux/types.h>` and uses ioctl command encodings supplied by Linux UAPI headers.

## Integration Points
- This is the contract for `/dev/mtdN` and `/dev/mtdNro` users such as flash utilities, boot image writers, and UBI attach tooling.
- `mtd-user.h` re-exports typedef aliases for older user-space source compatibility.

## Risks
- The declarations are UAPI: field order, field size, padding, ioctl numbers, enum values, and namespace offsets are ABI and must not be changed casually.
- User space and kernel code may be built for different word sizes, so pointer-like values must stay in fixed-width or aligned integer fields where the header already uses that pattern.
- Raw mode bypasses normal ECC handling and can permanently corrupt NAND contents if used incorrectly.
- Several older structures contain 32-bit offsets or user pointers; new code should prefer the 64-bit request forms where available.
- The header explicitly reserves the removed ioctl number 9, so new commands must avoid colliding with historical ABI.

## Test/Build Signals
- Build signal is successful compilation of utilities including `mtd/mtd-abi.h` or `mtd/mtd-user.h`.
- Runtime signals include correct `MEMGETINFO` geometry, erase/write alignment success, expected ECC stats, and stable bad-block handling on test devices or emulators.

