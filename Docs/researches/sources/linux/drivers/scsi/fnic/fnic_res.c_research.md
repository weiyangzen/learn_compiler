# Research: sources/linux/drivers/scsi/fnic/fnic_res.c

## Purpose

`fnic_res.c` retrieves vNIC firmware configuration, clamps it to driver-supported limits, counts vNIC hardware resources, allocates and initializes WQ/RQ/CQ/interrupt resources, and frees them during failure or removal.

## Important APIs/Data Structures

- `fnic_get_vnic_config()` reads `struct vnic_fc_config` fields from firmware using `vnic_dev_spec()`, applies minimum/maximum bounds, aligns descriptor counts, defaults missing role/copy-WQ count, and logs effective settings.
- `fnic_set_nic_config()` formats and sends `CMD_NIC_CFG` to configure NIC behavior such as VLAN stripping.
- `fnic_get_res_counts()` reads available resource counts for WQ, RQ, CQ, and interrupt controls.
- `fnic_alloc_vnic_resources()` allocates raw WQs, copy WQs, RQs, CQs, interrupt controls, initializes queue/CQ/intr control blocks, dumps initial stats, and clears LIF stats.
- `fnic_free_vnic_resources()` frees all allocated vNIC resource objects.

## Control Flow

Configuration retrieval is field-by-field; any read error aborts. After reads, the driver ensures an initiator role is set, normalizes descriptor counts and timeout/throttle/LUN values, handles older firmware with zero `wq_copy_count`, caps copy queues to `FNIC_WQ_COPY_MAX`, and emits diagnostic logs.

Resource allocation follows the hardware topology: one raw WQ for FCS frames, configured copy WQs for SCSI I/O, RQs for FCS receive frames, CQs for each RQ/raw WQ/copy WQ, and interrupt controls. It then derives error interrupt behavior from interrupt mode, initializes RQs and WQs with CQ/error offsets, initializes copy WQs with CQ index zero as required by this hardware interface, initializes all CQs with interrupt offsets, initializes interrupt throttling/masking behavior, and primes stats.

On allocation failure, `fnic_alloc_vnic_resources()` calls `fnic_free_vnic_resources()` to unwind all resource objects.

## Dependencies

This file depends on vNIC resource/device/WQ/RQ/CQ/intr/stats APIs, descriptor definitions, `struct fcpio_host_req`, PCI device logging, and fnic configuration fields.

## Integration Points

`fnic_probe()` calls `fnic_get_vnic_config()`, `fnic_get_res_counts()`, `fnic_set_intr_mode()`, and then `fnic_alloc_vnic_resources()`. `fnic_main.c` enables/cleans these resources later; `fnic_isr.c` depends on selected counts and interrupt offsets; `fnic_res.h` provides descriptor-posting helpers used by FCS and SCSI paths.

## Risks

Resource counts are mutated by interrupt-mode selection before allocation; ordering matters. Copy-WQ CQ allocation uses `wq_copy_desc_count * 3`, so firmware completion volume assumptions are encoded here. Legacy INTx requires a valid legacy PBA resource. Error interrupt enable differs for MSI versus INTx/MSI-X. If firmware returns unexpected but in-range values, the driver trusts them after clamping.

## Test/Build Signals

Build should validate vNIC API signatures and descriptor sizes. Runtime signals include logged effective configuration, expected queue/CQ/intr counts for interrupt mode, successful stats dump/clear, queue initialization with correct CQ indexes, and clean unwinding when injecting allocation failures at each resource stage.
