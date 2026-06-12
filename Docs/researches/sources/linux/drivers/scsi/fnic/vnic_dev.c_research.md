# Research: sources/linux/drivers/scsi/fnic/vnic_dev.c

## Purpose
This file implements the Cisco vNIC device core for FNIC: BAR resource discovery, coherent descriptor-ring allocation, firmware/device command submission, notification/stat/fw-info buffers, and registration teardown.

## Important APIs/Data Structures
`struct vnic_dev` stores private driver pointer, PCI device, resource table, interrupt mode, devcmd1/devcmd2 state, cached DMA buffers, proxy mode, and command argument staging. `struct devcmd2_controller` owns the WQ-backed devcmd2 command and result rings. Public APIs include `vnic_dev_register()`, `vnic_dev_unregister()`, `vnic_dev_get_res_count()`, `vnic_dev_get_res()`, descriptor ring helpers, `vnic_dev_cmd_init()`, `vnic_dev_cmd()`, firmware/stat/spec accessors, link notification accessors, open/close/enable/disable/init/reset commands, MAC/filter/address commands, and interrupt-mode accessors.

## Control Flow
Registration stores PCI/private context and walks the BAR0 resource table, mapping supported resource types. Ring allocation aligns descriptor count, descriptor size, and base DMA address, then clears the ring and seeds `desc_avail`. Command initialization prefers `RES_TYPE_DEVCMD2`; if absent it falls back to MMIO devcmd1. Devcmd1 writes args and command registers then polls status. Devcmd2 posts a command descriptor to a WQ, rings `posted_index`, then polls a color-coded result slot. Higher-level wrappers stage command args, call `vnic_dev_cmd()`, and decode results into cached driver state.

## Dependencies
The file depends on PCI DMA APIs, MMIO accessors, Cisco vNIC resource/devcmd ABI headers, `vnic_wq` for devcmd2, and Linux delay/memory-ordering primitives.

## Integration Points
All FNIC queue modules use `vnic_dev_get_res()` and descriptor-ring helpers. FNIC initialization uses firmware info, device specs, open/init/enable, notify, and stats commands. Interrupt and link code reads notify data via checksum-protected `vnic_devcmd_notify` copies.

## Risks
Resource discovery only maps BAR0 resources and must match firmware-provided offsets/counts. Devcmd polling is timeout-based, so firmware stalls propagate as `-ETIMEDOUT`. Devcmd2 uses ring indexes and color bits; stale indexes or surprise removal return hard errors. `vnic_dev_spec()` writes output even if the command returns an error, so callers must check `err`.

## Test/Build Signals
Build validates ABI structures and queue helper references. Runtime signals include successful resource count logging, devcmd2 initialization or graceful devcmd1 fallback, successful firmware info/stat dumps, and clean teardown of all coherent allocations.
