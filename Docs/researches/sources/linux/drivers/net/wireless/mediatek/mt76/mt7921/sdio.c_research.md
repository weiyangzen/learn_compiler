# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt7921/sdio.c

## Purpose
This file implements the MT7921S SDIO bus driver: SDIO ID matching, probe/remove, SDIO interrupt parsing, TX/RX worker wrapping with runtime PM, common device registration, and suspend/resume handling.

## Important APIs/data structures
The module driver is `mt7921s_driver` with `mt7921s_table` matching MT7921 and MT7902 SDIO IDs. Internal functions include `mt7921s_txrx_worker()`, `mt7921s_unregister_device()`, `mt7921s_parse_intr()`, `mt7921s_probe()`, `mt7921s_remove()`, `mt7921s_suspend()`, and `mt7921s_resume()`. The SDIO interrupt payload is `struct mt7921_sdio_intr` from `mt7921.h`.

## Control flow
Probe allocates mt76/mt792x device state, assigns firmware features and SDIO HIF ops, initializes SDIO bus access, reads chip revision, installs interrupt parsing storage, allocates RX queues and TX resources, starts an SDIO TX/RX worker with FIFO scheduling, and calls `mt7921_register_device()`. The worker first tries to hold a runtime PM reference; if the chip is asleep it queues wake work, otherwise it runs generic SDIO TX/RX handling and releases PM. Interrupt parsing reads `MCR_WHISR`, validates RX packet counts, and maps raw arrays into generic `mt76s_intr` pointers. Suspend stops PM/reset/ROC work, obtains driver ownership, enables deep sleep, disables workers, drains TX queues, requests HIF suspend, disables SDIO workers, returns firmware ownership, and asks the host to keep power. Resume clears suspend, obtains driver ownership, enables workers, restores deep sleep and HIF suspend state, and resets on failure.

## Dependencies
The file depends on Linux MMC/SDIO APIs, mt76 SDIO helpers, connac2 MAC helpers, common MT7921 ops and registration, and SDIO-specific reset/MCU functions declared in `mt7921.h` but implemented in sibling SDIO files outside this work item.

## Integration points
`Makefile` links this into `mt7921s.o` with `sdio_mac.o` and `sdio_mcu.o`. Driver ops reuse common `mt7921_queue_rx_skb()`, `mt7921_rx_check()`, station callbacks, channel setting, and USB/SDIO TX helpers from `mac.c`. HIF ops connect common reset/firmware flows to SDIO-specific implementations.

## Risks
Interrupt parsing trusts firmware-provided RX lengths after count validation; count limits must match `struct mt7921_sdio_intr`. Suspend must correctly drain SDIO TX queues before HIF suspend or data may be lost. Runtime PM interactions in the worker can defer TX/RX until wake work runs. Error paths must deinitialize SDIO and free mt76 device state without leaving worker tasks active.

## Test/build signals
Build with `CONFIG_MT7921S`. Runtime signals include SDIO probe for supported IDs, correct ASIC revision read, IRQ parsing without `-EINVAL`, TX/RX traffic, runtime PM wake behavior, suspend/resume with `MMC_PM_KEEP_POWER`, and clean remove. MT7902 SDIO firmware selection should be tested separately.
