# Research: sources/linux/include/linux/bcm47xx_nvram.h

## Purpose
This header declares the Broadcom BCM47xx NVRAM access interface used to initialize and query board configuration stored in memory or I/O-mapped flash-backed regions.

## Important APIs/Data Structures
The active APIs under `CONFIG_BCM47XX_NVRAM` are `bcm47xx_nvram_init_from_iomem()`, `bcm47xx_nvram_init_from_mem()`, `bcm47xx_nvram_getenv()`, `bcm47xx_nvram_gpio_pin()`, `bcm47xx_nvram_get_contents()`, and `bcm47xx_nvram_release_contents()`. Disabled builds provide inline stubs returning `-ENOTSUPP`, `NULL`, or no-op release behavior.

## Control Flow
Platform code initializes the NVRAM source first, then drivers query key/value entries or board GPIO pin assignments. Full contents can be copied into vmalloc memory and later released with `vfree()` through the helper.

## Dependencies
It depends on errno values, fixed-width types, I/O memory annotations, and vmalloc release.

## Integration Points
BCM47xx platform setup, wireless/ethernet board data, GPIO assignment, SPROM fallback, and board-specific drivers can consume this interface.

## Risks
Risks include calling query APIs before initialization, missing disabled-config handling, truncating values into too-small buffers, and leaking contents returned by `get_contents()`.

## Test/Build Signals
Builds should cover enabled and stub configurations. Runtime signals include successful key lookup, expected `-ENOTSUPP` in disabled builds, valid GPIO parsing, and leak-free contents release.
