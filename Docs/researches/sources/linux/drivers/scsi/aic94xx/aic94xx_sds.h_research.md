# Research: sources/linux/drivers/scsi/aic94xx/aic94xx_sds.h

## Purpose

`aic94xx_sds.h` is the public header for AIC94xx shared-data-structure and flash support. It defines flash manufacturer/device identifiers, flash operation result codes, BIOS image metadata structures, and prototypes for flash verify/write/status/erase/type helpers.

The header exposes only the low-level flash-update interface and image-format constants; most OCM and manufacturing-sector parsing structures remain private in `aic94xx_sds.c`.

## Important APIs and Data Structures

The flash-method enum defines `FLASH_METHOD_UNKNOWN`, `FLASH_METHOD_A`, and `FLASH_METHOD_B`. Manufacturer and device IDs include AMD, ST, Fujitsu, Macronix, Intel, and supported device variants such as `FLASH_DEV_ID_AM29LV008BT`, `FLASH_DEV_ID_STM29W800DT`, and `FLASH_DEV_ID_MX29LV800BT`.

Status and geometry constants include DQ status bit masks, write/erase polling delays, `FLASH_SECTOR_SIZE`, and `FLASH_SECTOR_SIZE_MASK`. Result codes include `FLASH_OK`, `FAIL_VERIFY`, `FAIL_RESET_FLASH`, `FAIL_FIND_FLASH_ID`, `FAIL_ERASE_FLASH`, `FAIL_WRITE_FLASH`, and `FLASH_IN_PROGRESS`.

Image metadata structures are `controller_id`, `image_info`, and `bios_file_header`. Public functions are `asd_verify_flash_seg`, `asd_write_flash_seg`, `asd_chk_write_status`, `asd_check_flash_type`, and `asd_erase_nv_sector`.

## Control Flow

This header has no executable control flow. It defines the constants used by `aic94xx_sds.c` to identify flash chips, choose command sequences, poll completion, erase sectors, program bytes, and verify flash contents.

The intended caller flow is to detect flash type with `asd_check_flash_type`, erase with `asd_erase_nv_sector`, program with `asd_write_flash_seg`, and optionally verify with `asd_verify_flash_seg`. `asd_write_flash_seg` internally performs detection, erase, programming, polling, and reset.

## Dependencies

The prototypes depend on `struct asd_ha_struct`, which is declared in the broader driver headers. The structures use kernel integer types such as `u8` and `u32`.

The constants are tightly coupled to `aic94xx_sds.c` and to the supported parallel flash devices' command protocols.

## Integration Points

`aic94xx_sds.c` is the direct implementation consumer. Other driver code can include this header to request flash verification, programming, erase, and type detection.

The BIOS image structures are suitable for code that validates or parses adapter BIOS image files before writing them to flash, although the listed implementation file primarily focuses on segment operations.

## Risks

Public constants expose hardware programming sequences indirectly. Misuse by callers can erase or overwrite adapter flash. The prototypes do not encode bounds, alignment, or authorization policy, so callers must validate image size, destination offsets, checksums, and controller identity before programming.

Result codes are integer macros rather than `errno` values, so callers must not assume normal negative-error semantics for flash operation failures.

## Test and Build Signals

Build signals include successful inclusion with the broader aic94xx host-adapter type definitions and no conflicts with flash ID constants.

Runtime signals come from `aic94xx_sds.c`: correct flash method detection, erase/write polling success, verify success, and correct failure-code propagation for unsupported flash IDs or programming errors.
