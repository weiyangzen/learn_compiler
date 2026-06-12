# Research: sources/linux/drivers/remoteproc/ti_k3_m4_remoteproc.c

## Purpose
This file implements TI K3 Cortex-M4 remoteproc support, currently for the AM64 M4F subsystem. It provides platform probe logic and compatible data while using common K3 lifecycle, memory, mailbox, and TI-SCI helpers.

## Important APIs/Data Structures
The `k3_m4_rproc_ops` table wires common K3 prepare, unprepare, start, stop, attach, detach, kick, address translation, and loaded-resource-table callbacks. The compatible data `am64_m4_data` defines two internal memory regions, `iram` at device address `0x0` and `dram` at `0x30000`, with 1 KiB boot alignment and local-reset usage.

## Control Flow
Probe obtains match data and firmware name, allocates a managed remoteproc, disables IOMMU, disables recovery, initializes `struct k3_rproc`, gets TI-SCI handle/device ID, obtains reset, creates and requests a TI-SCI processor control object, maps internal memories, initializes reserved memory, queries reset and power state, chooses detached IPC-only mode if the processor is already powered, requests the mailbox, and registers the remoteproc with the core. Runtime boot, stop, attach, detach, kicks, and address translation all flow through common K3 callbacks.

## Dependencies
The file depends on OF address/reserved memory, TI-SCI processor control, reset control, mailbox support through common K3 code, platform devices, and remoteproc managed allocation/registration.

## Integration Points
It matches `ti,am64-m4fss` and uses `ti_k3_common.c` for shared behavior. Remoteproc core supplies default ELF loading through `rproc_alloc_ops()` because this ops table does not override load/parse/sanity/get-boot callbacks. Virtio/rpmsg integration occurs through the common mailbox kick and core vdev handling.

## Risks
Recovery is disabled by default, so faults require external handling. IPC-only mode is selected based on power state, with reset state read but not otherwise used in this file. Device data must match DT resource names exactly (`iram`, `dram`) or common memory mapping fails. As with other K3 users, reserved memory contracts and the fixed common loaded-resource-table behavior are critical.

## Test/Build Signals
Runtime signals include successful firmware-name parsing, TI-SCI and reset acquisition, memory mapping, "configured M4F for IPC-only mode" or "remoteproc mode", mailbox request success, and remoteproc registration. Build signals include OF match table generation and platform driver registration as `k3-m4-rproc`.
