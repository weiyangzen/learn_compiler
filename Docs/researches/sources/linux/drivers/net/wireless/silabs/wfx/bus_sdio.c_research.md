# Research: sources/linux/drivers/net/wireless/silabs/wfx/bus_sdio.c

## Purpose
`bus_sdio.c` implements the WFX SDIO backend: Device Tree matching, SDIO register/data access, IRQ handling, power-management hooks, probe, and removal.

## Important APIs/Data Structures
`struct wfx_sdio_priv` stores the SDIO function, core `wfx_dev`, queue-mode RX/TX buffer IDs, and optional out-of-band IRQ. `wfx_sdio_hwbus_ops` supplies the common bus callbacks. Platform data entries select firmware and PDS file names for WF200 boards.

## Control Flow
Probe validates function 1, matches Device Tree platform data, enables the SDIO function, sets block size, initializes common WFX core, and calls `wfx_probe()`. IO callbacks map register IDs to SDIO addresses and rotate queue buffer IDs. IRQ subscription either claims SDIO function IRQ or requests an external threaded IRQ.

## Dependencies
It depends on MMC/SDIO core APIs, OF IRQ parsing, PM helpers, `wfx_init_common()`, `wfx_probe()`, BH RX requests, and `hwio` register semantics.

## Integration Points
This file binds SDIO devices into the shared WFX core and participates in WoWLAN/host power management through wake-capable SDIO or external IRQ.

## Risks
Silabs SDIO IDs are not reliable, so Device Tree matching is required. Queue-mode buffer ID rotation and block-size alignment must match firmware expectations. External IRQ and SDIO IRQ paths require different cleanup behavior.

## Test/Build Signals
Signals include SDIO probe on declared DT nodes, firmware/PDS loading, IRQ-driven RX, suspend/resume with `MMC_PM_KEEP_POWER`, and removal disabling the SDIO function after `wfx_release()`.
