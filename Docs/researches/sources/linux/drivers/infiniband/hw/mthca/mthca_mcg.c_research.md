# Research: sources/linux/drivers/infiniband/hw/mthca/mthca_mcg.c

## Purpose
This file manages MTHCA multicast group membership entries. It attaches and detaches queue pairs from firmware multicast group records, maintains auxiliary multicast group chains, and initializes the allocator that owns non-hash overflow multicast entries.

## Important APIs and Data Structures
`struct mthca_mgm` is the on-device multicast group memory record: a next-chain index, a 16-byte MGID, and `MTHCA_QP_PER_MGM` QP slots with valid bits in bit 31. `find_mgm()` is the central lookup helper. Public entry points are `mthca_multicast_attach()`, `mthca_multicast_detach()`, `mthca_init_mcg_table()`, and `mthca_cleanup_mcg_table()`.

## Control Flow
Attach allocates a mailbox, locks `dev->mcg_table.mutex`, resolves the MGID hash through `mthca_MGID_HASH()`, and walks the MGM/AMGM chain with `mthca_READ_MGM()`. If the hashed MGM is empty it seeds it; otherwise it allocates an AMGM with `mthca_alloc()` and links it from the previous MGM. It then inserts the QP number if absent and writes changed entries with `mthca_WRITE_MGM()`. Detach performs the same lookup, removes the QP slot by moving the last valid entry into the gap, writes the MGM, and if that was the last QP either clears/replaces the hashed MGM or unlinks and frees an AMGM.

## Dependencies
The file depends on `mthca_dev.h` for device limits and allocators, `mthca_cmd.h` for firmware commands, Linux mutex/mailbox allocation, and endian conversion helpers.

## Integration Points
The verbs provider registers these functions as `attach_mcast` and `detach_mcast`. The allocator is initialized during device resource setup with base MGM entries reserved for hash buckets and AMGM entries available for chaining.

## Risks
Correctness relies on holding the multicast table mutex around firmware reads, writes, and allocator changes. Chain corruption, stale `next_gid_index`, or freeing a base MGM would corrupt multicast delivery. The detach path assumes the valid QP entries are compact and uses `i - 1`; unexpected sparse firmware state would be hazardous.

## Test and Build Signals
Build coverage comes from compiling the MTHCA driver with multicast verbs enabled. Runtime signals include successful `ibv_attach_mcast`/`ibv_detach_mcast`, no `READ_MGM`/`WRITE_MGM` warnings, and stable multicast traffic across repeated attach, duplicate attach, detach, and AMGM exhaustion cases.
