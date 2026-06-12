# Research: sources/linux/drivers/scsi/snic/vnic_cq.c

## Purpose
This file implements allocation, initialization, cleanup, and free operations for vNIC completion queues used by `snic`.

## Important APIs/Data Structures
The public functions are `svnic_cq_alloc()`, `svnic_cq_init()`, `svnic_cq_clean()`, and `svnic_cq_free()`. The code operates on `struct vnic_cq`, `struct vnic_cq_ctrl`, and `struct vnic_dev_ring`.

## Control Flow
Allocation records queue index and vNIC device pointer, obtains the MMIO CQ control resource with `svnic_dev_get_res()`, and allocates an aligned descriptor ring. Initialization writes ring base, ring size, flow control, color enable, head/tail, interrupt enable, CQ entry/message controls, interrupt offset, and message address into MMIO registers. Cleaning resets consumer state, writes head/tail/color defaults, and zeroes the ring.

## Dependencies
The file depends on `vnic_dev.c` for resource lookup and descriptor-ring allocation, `vnic_cq.h` for control structure definitions, MMIO accessors, and `VNIC_PADDR_TARGET`.

## Integration Points
`snic_res.c` allocates and initializes CQs for WQ acknowledgements and firmware completions. `snic_io.c` and `snic_scsi.c` service those queues through inline helpers in `vnic_cq.h` and `vnic_cq_fw.h`.

## Risks
`svnic_cq_free()` assumes `cq->vdev` and ring metadata are still valid. Initialization writes directly to device MMIO and must occur only after resource discovery and descriptor allocation. CQ color initialization must match hardware producer expectations.

## Test/Build Signals
Runtime signals include successful CQ resource lookup, aligned ring allocation, correct interrupt delivery through programmed offsets, and clean ring reset during driver remove.
