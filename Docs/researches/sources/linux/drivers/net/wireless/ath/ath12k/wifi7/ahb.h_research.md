# Research: sources/linux/drivers/net/wireless/ath/ath12k/wifi7/ahb.h

## Purpose
This header exposes Wi-Fi 7 AHB registration functions and supplies stubs when AHB support is not built.

## Important APIs and Data Structures
- `ath12k_wifi7_ahb_init()` registers the Wi-Fi 7 AHB driver.
- `ath12k_wifi7_ahb_exit()` unregisters it.
- When `CONFIG_ATH12K_AHB` is disabled, the init stub returns success and exit is empty.

## Control Flow
The only control flow is compile-time selection of real declarations versus static inline stubs based on `CONFIG_ATH12K_AHB`.

## Dependencies
The header depends on the AHB config symbol and on callers including the needed ath12k base definitions elsewhere. It has no direct includes.

## Integration Points
`wifi7/core.c` calls these functions unconditionally, relying on stubs to keep non-AHB builds simple.

## Risks
The disabled stub returning zero means module init can succeed even though AHB devices will not bind. This is intended for PCI-only builds but can hide config mistakes if a platform expects AHB.

## Test and Build Signals
Compile Wi-Fi 7 with `CONFIG_ATH12K_AHB` both enabled and disabled. In disabled builds, no `ahb.o` linkage should be required, and module init should proceed to PCI initialization.
