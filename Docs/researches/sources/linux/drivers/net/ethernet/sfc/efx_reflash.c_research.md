# Research: sources/linux/drivers/net/ethernet/sfc/efx_reflash.c

## Purpose
Implements devlink firmware flashing for SFC devices by validating firmware container headers, mapping them to NVRAM partitions, erasing and writing NVRAM in aligned chunks, and completing or aborting the update through MCDI.

## Important APIs/Data Structures
- Header parsers handle Reflash, SmartNIC image, and SmartNIC bundle formats using constants from `fw_formats.h`.
- `efx_reflash_parse_firmware_data()` scans for the first recognizable firmware payload.
- `efx_reflash_erase_partition()` erases partitions with progress notifications.
- `efx_reflash_write_partition()` writes aligned chunks and pads the final chunk with `0xFF`.
- `efx_reflash_flash_firmware()` is the public devlink flash implementation.

## Control Flow
The flash entry point checks bundle-update capability, locks `reflash_mutex`, reports progress, selects either automatic partition mode or parsed firmware data, verifies NVRAM metadata/subtype, checks partition writability/protection/size/alignment, starts an NVRAM update, erases the partition if required, writes the image data, and finishes the update with polling. On erase/write failure it aborts update finish, unlocks, and reports failure.

## Dependencies
- CRC helpers from `<linux/crc32.h>`.
- Devlink status/extack APIs.
- Firmware layout constants from `fw_formats.h`.
- MCDI NVRAM operations from `mcdi.h` and protocol definitions from `mcdi_pcol.h`.

## Integration Points
- Called by `efx_devlink_flash_update()` from the devlink flash path.
- Uses `efx->devlink` for progress notifications and `efx->type` capabilities such as `flash_auto_partition` and `mcdi_max_ver`.
- Relies on firmware to perform deeper compatibility validation after the driver performs format and subtype checks.

## Risks
- The parser intentionally scans every offset to handle prepended signatures; malformed images could be expensive but are bounded by firmware size.
- Alignment and partition size checks must be strict to avoid invalid NVRAM writes.
- Padding final writes with `0xFF` assumes erased-flash semantics.
- Update finish must abort on earlier errors without masking the original return code.

## Test/Build Signals
- Build coverage validates firmware format constants and MCDI NVRAM APIs.
- Runtime validation includes successful devlink flash, unsupported partition/image rejection, protected partition rejection, oversize image rejection, progress notifications, and recovery after aborted writes.
