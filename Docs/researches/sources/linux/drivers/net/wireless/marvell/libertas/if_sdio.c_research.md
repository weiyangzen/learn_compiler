# Research: sources/linux/drivers/net/wireless/marvell/libertas/if_sdio.c

## Purpose
`if_sdio.c` implements the SDIO transport for full Libertas firmware. It probes Marvell SDIO WLAN functions, loads helper/main firmware when needed, moves command/data/event packets between firmware and the Libertas core, and handles SDIO-specific power management.

## Important APIs/data structures
`struct if_sdio_card` stores the `sdio_func`, Libertas private pointer, model, I/O port, scratch register choice, aligned transfer buffer, packet queue, workqueue, reset work, power-on waitqueue, and RX unit. `struct if_sdio_packet` wraps queued host-to-card transfers. The driver exposes callbacks through `lbs_private`: `hw_host_to_card`, deep-sleep hooks, reset hook, and runtime power save/restore hooks.

## Control flow
Probe identifies the model from SDIO card strings, chooses the scratch register, allocates queues/work, calls `lbs_add_card`, installs callbacks, and powers the card on. Power-on enables the SDIO function, reads the I/O port, checks firmware status, possibly requests firmware asynchronously, and finishes by claiming IRQs, enabling interrupts, setting `fw_ready`, sending `CMD_FUNC_INIT` for SD8688, and starting the Libertas card. Interrupt handling reads `IF_SDIO_H_INT_STATUS`, acknowledges causes, completes downloads on `DNLD`, and reads card packets on `UPLD`. Host-to-card calls enqueue an SDIO-framed packet and a worker writes it as one aligned transaction.

## Dependencies
The file depends on Linux MMC/SDIO APIs, runtime PM, firmware loading, netdevice allocation through the Libertas core, and command/descriptor constants from `host.h` and `if_sdio.h`.

## Integration points
It integrates upward through `lbs_add_card`, `lbs_start_card`, `lbs_process_rxed_packet`, `lbs_notify_command_response`, `lbs_queue_event`, and `lbs_host_to_card_done`. It integrates downward through SDIO byte register access and `sdio_readsb`/`sdio_writesb`.

## Risks
The source comments document fragile hardware: transfers must be single transactions and often padded/aligned. Firmware presence detection differs by model, SD8688 needs function init/shutdown, and reset is delegated to an external work item to avoid deadlock during MMC host removal. Runtime PM sequencing must keep `fw_ready`, IRQ ownership, and queued packets consistent.

## Test/build signals
Build signals are `CONFIG_LIBERTAS_SDIO`-style transport builds and SDIO driver registration. Runtime signals include successful firmware download logs, no "problem fetching packet" errors, command responses reaching the main thread, suspend/resume with wake criteria, and clean removal both for card eject and module unload.
