# Research: sources/linux/drivers/infiniband/hw/ocrdma/ocrdma_stats.c

## Purpose
`ocrdma_stats.c` implements OCRDMA statistics allocation, firmware counter refresh, debugfs presentation, reset handling, and PMA counter export. It converts the firmware RDMA stats response block into readable per-port debugfs files and supplies selected counters for management MAD port counters.

## Important APIs and Data Structures
- Public lifecycle functions: `ocrdma_init_debugfs()`, `ocrdma_rem_debugfs()`, `ocrdma_alloc_stats_resources()`, `ocrdma_release_stats_resources()`, `ocrdma_add_port_stats()`, and `ocrdma_rem_port_stats()`.
- Public PMA helper: `ocrdma_pma_counters()` writes transmit/receive data and packet counters into an outgoing MAD.
- Firmware refresh path: `ocrdma_update_stats()` calls `ocrdma_mbx_rdma_stats()` and updates PD counters from `dev->pd_mgr` when preallocation is active.
- Debugfs file operations: `ocrdma_dbgfs_ops_read()` formats selected stats blocks; `ocrdma_dbgfs_ops_write()` handles reset requests through the `reset_stats` file.
- Formatter helpers cover resource stats, RX stats, TX stats, WQE stats, doorbell errors, RX/TX QP errors, raw TX/RX debug words, and driver-side async/CQE error counters.
- `dev->stats_mem` stores coherent mailbox memory, a reusable debugfs output buffer, DMA address/size, and the embedded MQE used by `ocrdma_mbx_rdma_stats()`.

## Control Flow
- Global debugfs initialization creates the root `ocrdma` directory during module load.
- Per-device resource allocation initializes `dev->stats_lock`, allocates coherent DMA memory sized for the larger of stats request/response, and allocates a 4096-byte debugfs formatting buffer.
- `ocrdma_add_port_stats()` creates a PCI-name directory under the root and installs read-only stat files plus a write-only `reset_stats` file. Each file gets a persistent `struct ocrdma_stats` object with type and device pointer.
- A debugfs read rejects partial reads, locks `dev->stats_lock`, refreshes firmware stats at most once per second, dispatches by stat type to a formatter, and copies the generated string to userspace.
- A reset write accepts a single decimal value for `OCRDMA_RESET_STATS`; nonzero input issues a stats mailbox command with reset enabled.
- PMA counter export refreshes stats and fills `ib_pma_portcounters` fields with big-endian transmit/receive packet and data totals.

## Dependencies
- Local header `ocrdma_stats.h`, which includes `ocrdma.h` and `ocrdma_hw.h`.
- Firmware stats structures and error enums from `ocrdma_sli.h`.
- Hardware stats mailbox command `ocrdma_mbx_rdma_stats()` implemented in `ocrdma_hw.c`.
- Kernel debugfs, file operation, copy-to/from-user, mutex, jiffies, DMA coherent allocation, and formatting helpers.
- RDMA PMA/MAD structures from `<rdma/ib_pma.h>` and address helpers from `<rdma/ib_addr.h>`.

## Integration Points
- `ocrdma_main.c` initializes/removes global debugfs on module load/unload and adds/removes per-port stats around device registration/removal.
- `ocrdma_main.c` calls `ocrdma_alloc_stats_resources()` during resource allocation and `ocrdma_release_stats_resources()` during resource teardown.
- PMA queries from the verbs/MAD path call `ocrdma_pma_counters()` to populate standard port counter fields.
- Driver-side async and CQE error counters are incremented outside this file, mainly from hardware/verbs paths, then surfaced by `ocrdma_driver_dbg_stats()`.

## Risks
- If debugfs buffer allocation fails after DMA allocation in `ocrdma_alloc_stats_resources()`, the function returns false without freeing the already allocated DMA memory in this file. Caller cleanup may eventually run only if the device object proceeds through the expected error path.
- The debugfs output buffer is fixed at `OCRDMA_MAX_DBGFS_MEM` bytes. Most formatters use `ocrdma_add_stat()` bounds checks, but raw TX/RX debug formatters repeatedly call `snprintf()` without checking remaining capacity, so output size assumptions matter.
- Reads require the userspace buffer to be at least `strlen(data)` or return `-ENOSPC`; there is no partial-read support.
- Stats refresh is throttled by whole seconds based on `jiffies`; rapid reads can return cached values.
- PMA data counters divide bytes by four, matching IB counter units, so consumers must not interpret them as raw byte counts.

## Test and Build Signals
- Build should verify all `enum OCRDMA_STATS_TYPE` cases and firmware stats structures are available through `ocrdma_stats.h` and `ocrdma_sli.h`.
- Runtime debugfs testing should show `/sys/kernel/debug/ocrdma/<pci>/` entries for resource, RX, TX, WQE, doorbell, QP error, raw debug, driver debug, and reset stats after device add.
- Reading each file should trigger a successful stats mailbox refresh at least once per second and return complete text when the userspace buffer is large enough.
- Writing nonzero text to `reset_stats` should call the reset form of `ocrdma_mbx_rdma_stats()` and not affect unsupported stat files.
- PMA/MAD testing should confirm transmit/receive packet and data fields change consistently with traffic.
