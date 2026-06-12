# Research: sources/linux/drivers/net/wireless/broadcom/b43/bus.c

## Purpose
This file implements the B43 bus abstraction for BCMA and SSB hosts. It converts bus-specific device handles into a common `struct b43_bus_dev` with callback methods and normalized board/chip/core metadata.

## Important APIs and Data Structures
The exported constructors are `b43_bus_dev_bcma_init` under `CONFIG_B43_BCMA` and `b43_bus_dev_ssb_init` under `CONFIG_B43_SSB`. Common driver-data helpers are `b43_bus_get_wldev` and `b43_bus_set_wldev`. Each bus family supplies callback functions for power control, core enable/disable, 16/32-bit MMIO access, and block I/O.

## Control Flow
The constructor allocates a zeroed `b43_bus_dev`, records the bus type and native device pointer, installs bus-specific callbacks, normalizes `dev`, `dma_dev`, IRQ, board info, chip info, SPROM pointer, core ID, and core revision, and returns the abstraction to the caller. Later B43 code uses the callbacks through inline wrappers in `b43.h`. The get/set helpers switch on `bus_type` and forward to BCMA or SSB driver-data storage.

## Dependencies
The file depends on BCMA APIs when `CONFIG_B43_BCMA` is enabled and SSB APIs when `CONFIG_B43_SSB` is enabled. It includes `b43.h` and `bus.h`, and has an optional BCM47XX BCMA write-flush quirk.

## Integration Points
`main`-side probe paths use these constructors to attach B43 state to a BCMA or SSB core. `b43.h` MMIO wrappers call the callback fields initialized here. DMA code uses `dma_dev` and bus type; PHY/radio code uses SPROM and chip metadata.

## Risks
BCMA powerdown/powerup callbacks currently return success with commented-out calls, so behavior differs from SSB. Metadata normalization must stay correct across bus APIs. The BCM47XX flush quirk only applies under its config and relies on host/chip identification. Missing callbacks would break inline MMIO access broadly.

## Test and Build Signals
Build coverage needs BCMA-only, SSB-only, and combined configurations. Runtime validation includes successful device construction, correct board/chip/core metadata, working MMIO and block transfers, correct driver-data retrieval, and DMA using the normalized `dma_dev`.
