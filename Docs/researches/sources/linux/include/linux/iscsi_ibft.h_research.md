# Research: sources/linux/include/linux/iscsi_ibft.h

## Purpose
This header declares discovery state for the iSCSI Boot Format Table and the routine that reserves the table's physical memory region.

## Important APIs and Data Structures
It declares external `phys_addr_t ibft_phys_addr`, where zero means no iBFT was found. When `CONFIG_ISCSI_IBFT_FIND` is enabled, `reserve_ibft_region()` searches and reserves the table, using `IBFT_START` and `IBFT_END` as the 512 KiB to 1 MiB search bounds. Disabled builds provide a no-op stub.

## Control Flow
Early boot code calls `reserve_ibft_region()`, which locates the iBFT and updates `ibft_phys_addr`. Later iSCSI boot sysfs code can use that physical address to expose table data.

## Dependencies
The header depends on Linux fixed physical address types and the iBFT find configuration option.

## Integration Points
It integrates firmware iSCSI boot discovery with memory reservation and sysfs export of boot parameters.

## Risks
If the table is not reserved early, later memory allocation could overwrite it. Disabled builds silently skip discovery and leave consumers dependent on `ibft_phys_addr`.

## Test/Build Signals
Builds should cover iBFT find enabled and disabled. Runtime tests should verify table discovery inside the search window, reservation, zero-address behavior when absent, and sysfs export using the discovered address.
