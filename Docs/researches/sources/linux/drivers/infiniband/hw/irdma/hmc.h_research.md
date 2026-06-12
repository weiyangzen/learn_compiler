# Research: sources/linux/drivers/infiniband/hw/irdma/hmc.h

## Purpose
`hmc.h` defines the host memory context contract used by the IRDMA control path. It names every HMC resource type, defines SD/PD layout constants, describes direct and paged backing-store records, and declares the HMC allocation/programming APIs implemented by `hmc.c` and consumed by `hw.c` and `pble.c`.

## Important APIs/Data Structures
- `enum irdma_hmc_rsrc_type` enumerates QP, CQ, SRQ, ARP, MR, PBLE, timer, multicast, RRF, header, metadata, and out-of-order resources.
- `enum irdma_sd_entry_type` distinguishes invalid, paged, and direct SD entries.
- `struct irdma_hmc_obj_info` records object base, count, max count, size, and host/local memory placement.
- `struct irdma_hmc_info` is the top-level HMC descriptor with function id, object table, SD table, and a scratch array of SD indexes to program.
- `struct irdma_hmc_create_obj_info` and `struct irdma_hmc_del_obj_info` are the public request objects for object setup/teardown.

## Control Flow
The header encodes the assumptions used by implementation files: HMC object offsets are in FPM address space, SDs cover `IRDMA_HMC_DIRECT_BP_SIZE`, paged SDs hold `IRDMA_HMC_PD_CNT_IN_SD` PD entries, and each PD maps `IRDMA_HMC_PAGED_BP_SIZE`. Callers populate create/delete info with a resource type, start index, count, and SD entry type, then the implementation computes needed SD/PD entries and uses CQP SD update records from `struct irdma_update_sds_info`.

## Dependencies
`hmc.h` includes `defs.h` and uses `struct irdma_dma_mem`, `struct irdma_virt_mem`, `struct irdma_hw`, and `struct irdma_sc_dev` supplied through the wider driver include graph. It also declares VF/HMC helpers and no-CCQ SD update hooks that are implemented outside this file.

## Integration Points
`hw.c` uses HMC create/delete APIs for control initialization and shutdown. `pble.c` uses the SD/PD structures and helpers for PBLE memory. `irdma.h` supplies register bit definitions referenced by `hmc.c` when programming SD and invalidation commands.

## Risks
Constants in this header define hardware layout; changing SD counts, page sizes, or resource enum ordering would affect FPM layout and CQP commands. The `sd_indexes` array is sized to the maximum SD count, while batched CQP updates are limited separately by `IRDMA_MAX_SD_ENTRIES`, so callers must keep counts bounded.

## Test/Build Signals
Compile-time signals include enum/resource mismatches, missing struct definitions, and prototype drift. Runtime signals include HMC setup failures, invalid object count errors, PBLE initialization failures, and cleanup paths reporting busy SD/PD entries.
