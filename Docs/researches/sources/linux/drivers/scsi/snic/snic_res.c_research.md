# Research: sources/linux/drivers/scsi/snic/snic_res.c

## Purpose
This file retrieves firmware-provided vNIC configuration, counts hardware resources, allocates and initializes WQ/CQ/interrupt resources, clears stats, frees resources, and logs WQ errors.

## Important APIs/Data Structures
Important functions are `snic_get_vnic_config()`, `snic_get_res_counts()`, `snic_alloc_vnic_res()`, `snic_free_vnic_res()`, and `snic_log_q_error()`. It uses `struct vnic_snic_config`, `struct vnic_wq`, `struct vnic_cq`, `struct vnic_intr`, `struct wq_enet_desc`, `struct cq_enet_wq_desc`, and `struct snic_fw_req`.

## Control Flow
Configuration reads individual fields with `svnic_dev_spec()`, then clamps descriptor counts, data size, throttle count, timeouts, LUN count, and interrupt timer to driver-supported ranges. Resource allocation creates WQs, one CQ for WQ acknowledgements, a firmware-to-host CQ sized at three times WQ descriptors, interrupt resources, initializes WQ/CQ/INTR control registers, dumps/clears stats, and unwinds on failure.

## Dependencies
The file depends on vNIC resource discovery from `vnic_dev.c`, WQ helpers outside this work item, CQ helpers in `vnic_cq.c`, interrupt helpers in `vnic_intr.c`, and firmware/config definitions from local headers.

## Integration Points
`snic_main.c` calls config/resource functions during probe and cleanup. `snic_isr.c` relies on interrupt counts and CQ/WQ relationships initialized here. `snic_io.c` relies on WQ descriptor count for queue capacity.

## Risks
The source contains a duplicated `svnic_intr_init(&snic->intr[i],` line, which is a direct compile risk. The code asserts `snic->cq_count == 2 * snic->wq_count`, reflecting a fixed one-WQ/two-CQ design. Resource cleanup must be safe after partial allocation failures.

## Test/Build Signals
Build should catch the duplicated function call line if present. Runtime signals include correct config clamping, successful WQ/CQ/INTR allocation and register programming, initial stats dump/clear success, and useful WQ error-status logging when hardware reports queue errors.
