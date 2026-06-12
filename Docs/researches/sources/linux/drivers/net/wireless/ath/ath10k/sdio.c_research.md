# Research: sources/linux/drivers/net/wireless/ath/ath10k/sdio.c

## Purpose
Implements the ath10k SDIO HIF bus backend for QCA6174/QCA9377-like high-latency devices. It configures SDIO function registers, moves HTC/BMI traffic through mailboxes, handles interrupts, manages power/sleep state, supports crash dumping, and registers the ath10k core from an `sdio_driver`.

## Important APIs/Data Structures
The file provides `ath10k_sdio_hif_ops`, SDIO probe/remove, SDIO PM callbacks, NAPI poll, BMI exchange, diagnostic read/write, and firmware crash dump entry points. It operates on `struct ath10k_sdio`, `ath10k_sdio_bus_request`, `ath10k_sdio_rx_data`, `ath10k_mbox_info`, and IRQ register snapshots from `sdio.h`.

## Control Flow
Probe allocates ath10k core/private state, mailbox buffers, workqueues, request pools, NAPI, and registers with `ath10k_core_register`. Power-up configures CCCR drive strength/async IRQ mode/block size, enables the SDIO function, and disables stale interrupts. Start assigns mailbox windows, claims IRQ, enables mailbox/CPU/error/counter interrupts, and toggles mailbox sleep. IRQ handling releases the SDIO host, loops through pending mailbox/status processing, fetches RX packets or bundles, processes HTC trailers/lookaheads, queues RX completion work, pushes pending TX, and reclaims the host. TX is queued as async bus requests and completed through HTC callbacks.

## Dependencies
Depends on MMC/SDIO APIs, ath10k HTC/HIF/core/BMI/coredump/mac/debug layers, mailbox register definitions, host-interest offsets, workqueues, timers, NAPI, and skb queues.

## Integration Points
Integrates upward through `ath10k_hif_ops` (`tx_sg`, `diag_read`, `exchange_bmi_msg`, start/stop/power hooks) and downward through SDIO CMD52/CMD53 access. It uses host-interest flags for mailbox swap and reduced TX completion support and coredump helpers for firmware assert diagnostics.

## Risks
High-risk areas are mailbox length validation, RX bundle accounting, lookahead/trailer sequencing, async request lifetime, SDIO host claiming in interrupt context, sleep timer races, and crash-dump reads after firmware failure. Several code paths start recovery on malformed lengths or failed interrupt status reads, so false positives can reset the device.

## Test/Build Signals
Build requires SDIO, MMC, ath10k high-latency support, and matching device IDs. Runtime signals include successful `ath10k_sdio` probe, firmware boot over BMI, HTC service connection, WMI/HTT traffic, NAPI RX progress, suspend/resume with wake-capable devices, and crash logs containing register/ramdump data instead of bus timeouts.
