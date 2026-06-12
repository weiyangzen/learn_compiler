# Research: sources/linux/drivers/bcma/driver_chipcommon_sflash.c

## Purpose

This file detects ChipCommon-attached serial flash devices and prepares a BCMA-specific platform device describing the discovered flash size and geometry.

## Important APIs/Data Structures

- Global `struct platform_device bcma_sflash_dev` and `bcma_sflash_resource` form the deferred device template.
- `struct bcma_sflash_tbl_e` describes supported flash IDs, block sizes, and block counts.
- Three identification tables cover ST/Micron-like, SST, and Atmel parts.
- `bcma_sflash_cmd()` issues synchronous ChipCommon flash-control commands.
- `bcma_sflash_init()` performs detection and fills `struct bcma_sflash`.

## Control Flow

- `bcma_sflash_init()` switches on the ChipCommon flash-type capability.
- For ST-style flashes it sends deep-powerdown/resume commands, reads ID bytes, and searches either the SST or ST identification table depending on manufacturer ID.
- For Atmel flashes it issues a status command and decodes the relevant ID bits before table lookup.
- If a supported entry is found, the function fills `blocksize`, `numblocks`, total `size`, marks the flash as present, logs the discovery, adjusts the resource end address to the flash size, and stores the `struct bcma_sflash` pointer in platform data.
- Unsupported IDs or flash types return `-ENOTSUPP`.

## Dependencies

- Depends on ChipCommon flash control registers/constants and BCMA bus logging.
- Uses a global platform-device template to hand off data later.

## Integration Points

- Invoked by `driver_chipcommon.c` flash detection on SoC-hosted buses.
- Bridges BCMA serial-flash discovery into a later platform-device registration step.

## Risks

- Detection is table-driven and limited to known IDs; unsupported parts fail hard.
- Busy-wait polling in `bcma_sflash_cmd()` can time out if flash control is stuck.
- Global mutable platform-device state means the code assumes a simple singleton-style preparation model.

## Test/Build Signals

- Build inclusion depends on `CONFIG_BCMA_SFLASH`.
- Runtime signals include informational logs naming the detected flash and its geometry.
