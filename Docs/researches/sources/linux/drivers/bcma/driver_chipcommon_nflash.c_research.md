# Research: sources/linux/drivers/bcma/driver_chipcommon_nflash.c

## Purpose

This file detects and prepares ChipCommon-attached NAND flash on supported BCMA systems. It does not register the NAND platform device immediately; instead it fills platform data early so later code can register the device once full allocation support is available.

## Important APIs/Data Structures

- Global `struct platform_device bcma_nflash_dev` is the deferred platform-device template.
- `bcma_nflash_alt_name` selects an alternate device name when coexistence with another NAND driver matters.
- `bcma_nflash_init()` is the sole exported initializer here.
- Uses `struct bcma_nflash` embedded in `struct bcma_drv_cc` as the platform data payload.

## Control Flow

- `bcma_nflash_init()` first checks whether the bus/chip revision is one of the supported NAND-capable configurations.
- It then checks the ChipCommon NAND capability bit and returns `-ENODEV` if hardware does not report NAND.
- On supported NAND-booting rev-38 systems it marks `boot = true`, derives the active chip-select from a hardware register, fills Broadcom NAND platform data fields including partition probe types and ECC settings, and switches the platform-device name to the alternate string.
- Finally it marks NAND present and stores `&cc->nflash` as `bcma_nflash_dev.dev.platform_data` for later registration.

## Dependencies

- Depends on BCMA ChipCommon capability/status bits and Broadcom NAND platform data types.
- Uses the common `bcm47xxpart` partition probe list.

## Integration Points

- Called from `driver_chipcommon.c` during flash detection.
- Prepares a platform device that some later BCMA or board-specific code will register.

## Risks

- Support is intentionally narrow; unsupported boards return errors early.
- The file mutates a global `platform_device` template, so ordering and singleton assumptions matter.
- Chip-select derivation uses `ffs(reg) - 1`, which assumes the hardware register exposes exactly one active bit.

## Test/Build Signals

- Build inclusion depends on `CONFIG_BCMA_NFLASH`.
- Runtime signals are presence flags and populated platform data rather than immediate device registration.
