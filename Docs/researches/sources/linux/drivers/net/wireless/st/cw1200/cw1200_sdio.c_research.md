# Research: sources/linux/drivers/net/wireless/st/cw1200/cw1200_sdio.c

## Purpose
This file implements the SDIO transport frontend for CW1200 devices. It powers the hardware, registers with the SDIO subsystem, translates bus operations into `hwbus_ops`, subscribes IRQs, and invokes the common CW1200 core.

## Important APIs/data structures
`struct hwbus_priv` stores the `sdio_func`, core pointer, and SDIO platform data. The `cw1200_sdio_hwbus_ops` table provides SDIO implementations of memory read/write, host claim/release locking, alignment, and PM IRQ wake control. The file also defines `cw1200_sdio_ids`, the SDIO driver object, default Sagrad platform data, and `cw1200_sdio_set_platform_data`.

## Control flow
Module init powers the device with GPIO/platform callbacks and registers the SDIO driver. Probe accepts function 1, allocates `hwbus_priv`, enables the SDIO function, subscribes either GPIO or SDIO-function IRQs, then calls `cw1200_core_probe`. Disconnect unsubscribes IRQs, releases the core, disables the SDIO function, and frees state. Module exit unregisters the SDIO driver and powers the device off.

## Dependencies
It depends on MMC/SDIO APIs, GPIO descriptors, interrupt APIs, mac80211 types, platform data from `linux/platform_data/net-cw1200.h`, and local `cw1200.h`, `hwbus.h`, and `hwio.h`.

## Integration points
The common core calls back through `hwbus_ops`. IRQ handlers call `cw1200_irq_handler` while the SDIO host is claimed. PM suspend uses `cw1200_can_suspend` and requests `MMC_PM_KEEP_POWER`.

## Risks
The file notes only one device per system for global GPIO/platform state. Probe does not check the IRQ subscription status before core probe in detail. Board data is mandatory for non-default designs. Power sequencing and reset polarity must match hardware wiring.

## Test/build signals
Build with `CONFIG_CW1200_WLAN_SDIO`. Runtime signals are SDIO function probe, successful firmware startup via core probe, IRQ delivery, suspend retaining power, and clean disconnect/module unload.
