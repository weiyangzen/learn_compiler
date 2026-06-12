# Research: sources/linux/drivers/infiniband/hw/mthca/mthca_profile.c

## Purpose
This file builds the HCA context-memory profile used during device initialization. It sizes and lays out firmware resource tables for QPs, CQs, SRQs, multicast groups, MPTs, MTTs, UAR scratch, and related contexts.

## Important APIs and Data Structures
The single public API is `mthca_make_profile()`. Internally it uses a temporary `struct mthca_resource` array keyed by resource type. Inputs are `struct mthca_profile`, `struct mthca_dev_lim`, and `struct mthca_init_hca_param`; outputs are device limits and `init_hca` base/log fields.

## Control Flow
The function fills per-resource entry sizes from firmware limits and requested counts from `mthca_profile`. It converts counts into log counts, multiplies sizes, enforces at least one page per resource in mem-free mode, chooses available memory from Arbel ICM size or Tavor DDR space, sorts resources by descending size, and places them contiguously. It then switches by resource type to fill bases, log counts, table sizes, and MTHCA device limit fields.

## Dependencies
The file depends on `mthca_profile.h`, `mthca_dev.h`, device-limit structures, constants such as `MTHCA_RDB_ENTRY_SIZE`, `MTHCA_MGM_ENTRY_SIZE`, and `MTHCA_AV_SIZE`, plus `mthca_is_memfree()`.

## Integration Points
Device bring-up calls this before `INIT_HCA`. Later table initializers consume the base addresses and counts written into `dev->limits`, `dev->mr_table`, `dev->qp_table`, and `dev->uar_table`.

## Risks
Bad requested counts or entry sizes can overflow the available context memory and abort initialization. The sorted packing assumes power-of-two sizing/alignment behavior. Multicast groups are split equally into MGM and AMGM entries, so callers must request an even capacity that matches hash behavior.

## Test and Build Signals
Initialization logs showing resource base/size lines are direct runtime signals. Build coverage comes from MTHCA init. Validation should include Tavor and mem-free profiles, low-resource configurations, and failure cases where the requested profile exceeds memory.
