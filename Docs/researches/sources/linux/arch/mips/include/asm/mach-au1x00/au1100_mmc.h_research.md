# Research: sources/linux/arch/mips/include/asm/mach-au1x00/au1100_mmc.h

## Purpose
This header defines the AU1100 MMC/SD controller contract. It provides platform callback hooks for card-detect/power/readonly handling and documents the controller register map and bit fields needed to drive commands, data transfer, block sizing, and status/error handling.

## Important APIs/Data Structures
The main data structure is `struct au1xmmc_platform_data`, which supplies board-specific callbacks and an LED pointer. The rest of the API is macro-based: controller base addresses, register offsets (`SD_*`), and status/config/command bit fields such as `SD_CONFIG_*`, `SD_STATUS_*`, and `SD_CMD_*`.

## Control Flow
Board code passes `au1xmmc_platform_data` into the MMC host driver, which uses the callbacks to manage slot power and media state. The driver then sequences MMIO operations: configure clocks and mode, program block sizes and command arguments, launch a command with `SD_CMD_GO`, and poll or interrupt on `SD_STATUS_*` results.

## Dependencies
The header depends on `<linux/leds.h>` for the optional activity LED integration. It also assumes a separate host driver exists to interpret the controller register layout and invoke the platform callbacks.

## Integration Points
It integrates board wiring policy with the generic MMC host logic and the AU1100 SD controller hardware. Consumers need `au1000.h` for broader address/context and a platform registration path that supplies `au1xmmc_platform_data`.

## Risks
Many fields are named with placeholder-style suffixes like `xxx` and `xx1`, which makes the interface partially opaque and suggests incomplete documentation. Driver authors must also handle the close correspondence between config bits and status bits carefully to avoid clearing or misreading error conditions.

## Test/Build Signals
Build signals are straightforward because the header is self-contained aside from LED types. Runtime signals are reliable card-detect/power behavior, valid command completion, correct response decoding, and clean handling of overrun/timeout/readonly/media-change conditions.
