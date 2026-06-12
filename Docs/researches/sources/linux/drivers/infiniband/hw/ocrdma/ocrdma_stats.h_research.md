# Research: sources/linux/drivers/infiniband/hw/ocrdma/ocrdma_stats.h

## Purpose
`ocrdma_stats.h` declares the OCRDMA statistics/debugfs interface used by the main driver, hardware mailbox code, and MAD/PMA handling. It centralizes the debugfs buffer size, stat file type enum, and lifecycle/counter function prototypes for `ocrdma_stats.c`.

## Important APIs and Data Structures
- `OCRDMA_MAX_DBGFS_MEM` defines the fixed 4096-byte formatting buffer used by debugfs stat reads.
- `enum OCRDMA_STATS_TYPE` identifies each per-device debugfs file type: resource, RX, WQE, TX, doorbell errors, RX/TX QP errors, raw TX/RX debug stats, driver stats, and reset stats.
- Debugfs lifecycle APIs: `ocrdma_init_debugfs()` and `ocrdma_rem_debugfs()` manage the global root.
- Per-device stats lifecycle APIs: `ocrdma_alloc_stats_resources()`, `ocrdma_release_stats_resources()`, `ocrdma_add_port_stats()`, and `ocrdma_rem_port_stats()`.
- PMA integration API: `ocrdma_pma_counters()` fills standard IB management port counters from OCRDMA firmware stats.

## Control Flow
- The header itself has no runtime control flow.
- Module initialization calls the global debugfs init function, device add calls allocation and per-port creation, device remove calls per-port removal and resource release, and module exit removes the global root.
- MAD/PMA handling calls `ocrdma_pma_counters()` when a management counter response needs current transmit/receive values.

## Dependencies
- Includes `<linux/debugfs.h>` for debugfs types.
- Includes `ocrdma.h` for `struct ocrdma_dev`, stats containers embedded in the device, and general driver definitions.
- Includes `ocrdma_hw.h` so stats code can call hardware mailbox stats refresh and see firmware stats structures through `ocrdma_sli.h`.
- References `struct ib_mad`, which is available through the RDMA include context used by the including C files.

## Integration Points
- `ocrdma_main.c` uses the lifecycle APIs during module and device add/remove.
- `ocrdma_stats.c` implements all declarations in this header.
- `ocrdma_hw.c` supplies `ocrdma_mbx_rdma_stats()` through `ocrdma_hw.h`, making firmware refresh available to the stats implementation.
- MAD processing elsewhere in the driver can include this header to export PMA counters.

## Risks
- `OCRDMA_MAX_DBGFS_MEM` is a shared hard limit; adding more counters in `ocrdma_stats.c` without increasing or dynamically sizing the buffer can truncate or fail reads.
- Any enum reordering must stay aligned with switch handling and per-device `struct ocrdma_stats` setup in `ocrdma_stats.c`.
- Including `ocrdma_hw.h` pulls in the large SLI firmware contract, so this small stats interface indirectly depends on hardware ABI definitions.

## Test and Build Signals
- Build should confirm all declared functions are implemented once and visible to `ocrdma_main.c` and MAD handling code.
- Debugfs smoke tests should validate the enum-to-file mapping by reading every created stats file.
- PMA counter tests should confirm `ocrdma_pma_counters()` is callable wherever `struct ib_mad` responses are built.
