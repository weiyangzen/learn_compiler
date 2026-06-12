# Research: sources/linux/drivers/scsi/pm8001/pm8001_ctl.h

## Purpose

`pm8001_ctl.h` centralizes small constants and one inline accessor used by the pm8001 sysfs control/diagnostic implementation. Its values define firmware update chunk/header handling, BIOS-version offsets, flash status codes, and paging sizes for inbound/outbound queue sysfs dumps.

## Important APIs and Data Structures

- `IOCTL_BUF_SIZE`, `HEADER_LEN`, and `SIZE_OFFSET` describe the firmware image/request framing assumptions used by `pm8001_update_flash()`.
- `BIOSOFFSET` and `BIOS_OFFSET_LIMIT` select the byte range displayed by the `bios_version` sysfs attribute.
- `FLASH_OK`, `FAIL_OPEN_BIOS_FILE`, `FAIL_FILE_SIZE`, `FAIL_PARAMETERS`, `FAIL_OUT_MEMORY`, and `FLASH_IN_PROGRESS` are local status codes displayed by `update_fw`.
- `IB_OB_READ_TIMES` and `SYSFS_OFFSET` control how many 32-bit words are printed per queue-log read and how far the read cursor advances.
- `PM80XX_IB_OB_QUEUE_SIZE` and `PM8001_IB_OB_QUEUE_SIZE` document expected queue region sizes for different chip families.
- `pm8001_ctl_aap1_memmap(u8 *ptr, int idx, int off)` returns a 32-bit value at `ptr + idx * 32 + off`, matching the AAP1 log formatting in `pm8001_ctl.c`.

## Control Flow

This header has no standalone runtime control flow. Its constants shape the control paths in `pm8001_ctl.c`: firmware update loops, sysfs log pagination, BIOS byte extraction, and flash-status reporting. The inline helper is called repeatedly by the `aap_log` show handler to print two 32-byte rows from the AAP1 memory region.

## Dependencies

- The inline helper uses `u8` and `u32`, supplied indirectly by the including kernel headers in the C files that include this header.
- It is included by `pm8001_ctl.c` and `pm8001_hwi.c`; `pm8001_hwi.c` needs the firmware-control constants for flash/NVMD integration.

## Integration Points

- `pm8001_ctl.c` uses all local firmware/status/log constants for sysfs behavior.
- `pm8001_update_flash()` relies on `HEADER_LEN` and `IOCTL_BUF_SIZE` when splitting firmware images into requests for `fw_flash_update_req`.
- `pm8001_ctl_bios_version_show()` relies on `BIOSOFFSET` and `BIOS_OFFSET_LIMIT` to copy the displayed BIOS version.
- Queue diagnostic sysfs attributes rely on `IB_OB_READ_TIMES` and `SYSFS_OFFSET` to page through ring memory.

## Risks

- Constants encode firmware ABI assumptions. A firmware format change would require this header and the associated request builders to be updated together.
- `pm8001_ctl_aap1_memmap()` performs an unaligned raw pointer cast to `u32 *`; it assumes the caller passes aligned, valid, mapped memory.
- The queue-size constants are present but not the only sizing inputs; consumers also use runtime `max_q_num`, `PM8001_MPI_QUEUE`, and `iomb_size`, so mismatches can make diagnostics misleading.

## Test and Build Signals

- Compile coverage catches missing integer typedefs only through includers.
- Runtime signal is indirect: `aap_log`, `ib_log`, `ob_log`, `bios_version`, and `update_fw` sysfs attributes behave according to these constants.
- Firmware-update tests should validate that small images, undersized images, and valid chunked update files produce the expected `FAIL_FILE_SIZE`, firmware return codes, or `FLASH_OK`.
