# Research: sources/linux/drivers/infiniband/hw/mthca/mthca_dev.h

## Purpose
This is the central internal mthca driver header. It defines device identity, feature flags, resource table structures, command state, limits, logging macros, endian mailbox helpers, and prototypes shared across the driver.

## Important APIs/Data Structures
- Driver constants include `DRV_NAME`, version/date, HCA flags, maximum ports, resource entry sizes, opcodes, and EQ indexes.
- `struct mthca_cmd`, `mthca_limits`, `mthca_alloc`, `mthca_array`, and per-resource table structures describe global driver state.
- `struct mthca_dev` embeds `ib_device`, PCI device, firmware info, MMIO mappings, command state, limits, resource tables, catastrophic-error state, driver PD/MR/UAR, MAD agents, and active state.
- `MTHCA_GET` and `MTHCA_PUT` implement typed big-endian field extraction/insertion for firmware mailboxes.
- Function prototypes expose allocator, table, device registration, catas, UAR/PD/MR/EQ/CQ/SRQ/QP/AH/MAD, and multicast operations.

## Control Flow
The header has no standalone control flow. Inline helpers provide `to_mdev()` container conversion and `mthca_is_memfree()` mode checks. Macros route debug logging based on `CONFIG_INFINIBAND_MTHCA_DEBUG`.

## Dependencies
- Includes Linux synchronization, PCI, DMA, timer, list, mutex, and semaphore headers.
- Includes provider and doorbell headers.
- References RDMA core types through included provider declarations and prototypes.

## Integration Points
- Included by nearly every mthca source file and acts as the internal module contract.
- `mthca_main.c` allocates and initializes `struct mthca_dev`; other files fill in substructures.
- Command, EQ, CQ, AV, and catastrophic-error files use the shared tables and logging/helpers from this header.

## Risks
- Because this header is broad, field changes have high blast radius across the module.
- Mailbox helper macros allow only 1/2/4/8-byte fields; misuse intentionally falls into undefined external symbols.
- Mode flags such as `MTHCA_FLAG_MEMFREE`, `MTHCA_FLAG_DDR_HIDDEN`, and `MTHCA_FLAG_MSI_X` steer many hardware-specific branches, so stale flag state causes wrong teardown or MMIO paths.

## Test/Build Signals
- Build signal is comprehensive: almost all mthca objects compile against this header.
- Runtime signal is coherent device bring-up where resource limits, tables, commands, and provider callbacks agree on shared structure layout.
