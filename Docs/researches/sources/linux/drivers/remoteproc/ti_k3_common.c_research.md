# Research: sources/linux/drivers/remoteproc/ti_k3_common.c

## Purpose
This file contains shared TI K3 remoteproc support used by DSP and M4 drivers. It implements mailbox handling, kicks, reset/power sequencing through TI-SCI and reset controllers, internal/reserved memory mapping, IPC-only resource-table lookup, and common address translation.

## Important APIs/Data Structures
Exports include `k3_rproc_mbox_callback()`, `k3_rproc_kick()`, `k3_rproc_reset()`, `k3_rproc_release()`, `k3_rproc_request_mbox()`, `k3_rproc_prepare()`, `k3_rproc_unprepare()`, `k3_rproc_start()`, `k3_rproc_stop()`, `k3_rproc_attach()`, `k3_rproc_detach()`, `k3_get_loaded_rsc_table()`, `k3_rproc_da_to_va()`, `k3_rproc_of_get_memories()`, `k3_mem_release()`, `k3_reserved_mem_init()`, and `k3_release_tsp()`. It operates on `struct k3_rproc`, `struct k3_rproc_mem`, and device data from `ti_k3_common.h`.

## Control Flow
Mailbox callbacks classify special messages such as crash and echo replies, ignore reserved mailbox protocol values, and dispatch valid notify IDs to `rproc_vq_interrupt()`. Kicks send the virtqueue ID through the mailbox. Reset/release choose local reset control or TI-SCI module get/put depending on `uses_lreset`. Prepare asserts local reset when needed, verifies it, then powers the module for internal RAM loading; unprepare reverses module power unless detaching. Start and stop release/assert reset. Attach/detach are no-ops for IPC-only mode. Memory initialization maps named internal RAM resources and reserved-memory regions; reserved memory index 0 is used for vring DMA, later regions become static carveouts. Address translation checks internal RAM by remote-view and SoC-view addresses, then reserved DDR regions. IPC-only resource-table lookup returns the first reserved region with a fixed 256-byte size.

## Dependencies
The file depends on mailbox APIs, OMAP mailbox protocol constants, TI-SCI processor control, reset control, OF address/reserved memory, MMIO mapping, and remoteproc internal virtqueue interrupt helpers.

## Integration Points
`ti_k3_dsp_remoteproc.c` and `ti_k3_m4_remoteproc.c` compose their `rproc_ops` from these functions. The common code feeds remoteproc core address translation, loaded resource-table access, and virtio notifications.

## Risks
IPC-only resource-table size is hard-coded to 256 bytes and assumes firmware places the table at the base of reserved memory region 1. Reserved DDR `dev_addr` is cast from physical start to `u32`, so 64-bit address regions are explicitly unsupported. Crash mailbox messages only log because recovery is disabled by K3 drivers in this group. Reset sequencing differs for `uses_lreset`, making device data correctness critical.

## Test/Build Signals
Runtime signals include mailbox request success, echo replies, dropped unknown mailbox messages, internal/reserved memory debug mappings, TI-SCI reset errors, and IPC-only versus remoteproc mode logs from consuming drivers. Build signals are exported GPL symbols used by K3 DSP/M4 modules.
