# Research: sources/linux/drivers/infiniband/hw/mthca/mthca_av.c

## Purpose
This file creates, destroys, reads, and queries mthca UD address vectors and converts between InfiniBand static rates and hardware rate encodings.

## Important APIs/Data Structures
- `struct mthca_av` is the hardware address-vector image containing port/PD, LID, GID index, service level, rate, hop limit, traffic class, flow label, and destination GID.
- `mthca_rate_to_ib()` and `mthca_get_rate()` translate between mthca rate fields and verbs `enum ib_rate`.
- `mthca_create_ah()` builds an AH in kmalloc memory, an HCA-attached AV slot, or a DMA pool depending on device mode and PD state.
- `mthca_destroy_ah()`, `mthca_read_ah()`, `mthca_ah_query()`, and `mthca_ah_grh_present()` expose AH lifecycle/query helpers.
- `mthca_init_av_table()` and `mthca_cleanup_av_table()` manage the Tavor AV allocator, DMA pool, and optional DDR AV mapping.

## Control Flow
AH creation first selects storage: native memfree uses kmalloc, Tavor may allocate an on-HCA DDR AV for non-special QP PDs, and failure or ineligible cases fall back to PCI DMA pool memory. The AV is then filled from `rdma_ah_attr`, including GRH fields when present. On-HCA AVs are copied to MMIO space and the temporary CPU buffer is freed.

## Dependencies
- Includes RDMA verbs and cache headers for AH attributes and rate conversion.
- Uses mthca allocation helpers, DMA pools, and PCI BAR mappings from `mthca_dev.h`.
- Depends on device limits such as `stat_rate_support` and `gid_table_len`.

## Integration Points
- Provider AH operations and UD send WQE construction consume the `mthca_ah` AV state.
- MAD handling uses AH creation to maintain subnet-manager address handles.
- AV table setup is part of HCA setup in `mthca_main.c`.

## Risks
- Rate encoding differs between Tavor and memfree hardware; unsupported static rates fall back to rate code 1.
- On-HCA AV query/read is intentionally unsupported in some paths, so callers must handle `-EINVAL` or `-ENOSYS`.
- Hidden DDR configuration disables the on-HCA AV mapping and changes allocation behavior.

## Test/Build Signals
- Build signal is successful linkage with provider AH callbacks and QP send code.
- Runtime signals include UD traffic, SM trap forwarding, AH query results for non-on-HCA AHs, and clean teardown of AV table resources.
