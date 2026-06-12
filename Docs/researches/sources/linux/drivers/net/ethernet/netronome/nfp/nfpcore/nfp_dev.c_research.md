# Research: sources/linux/drivers/net/ethernet/netronome/nfp/nfpcore/nfp_dev.c

## Purpose
This file defines static ASIC capability data for supported NFP device families and their virtual functions. It centralizes DMA mask, queue-controller geometry, and PF-only PCIe BAR offsets.

## Important APIs/Data Structures
The exported data object is `const struct nfp_dev_info nfp_dev_info[NFP_DEV_CNT]`. Entries cover NFP3800 PF/VF and NFP4000/NFP5000/NFP6000 PF/VF classes. Fields include `dma_mask`, queue-controller masks/sizes, `chip_names`, `pcie_cfg_expbar_offset`, `pcie_expl_offset`, and `qc_area_sz`.

## Control Flow
There is no control flow. Probe code selects the correct indexed entry and passes it to other initialization paths, especially PCIe CPP setup.

## Dependencies
It depends on Linux DMA mask, kernel bit, and size macros plus declarations from `nfp_dev.h`.

## Integration Points
`nfp6000_pcie.c` uses PF-specific PCIe offsets and chip name strings. Queue-controller setup elsewhere in the driver is expected to use the queue geometry fields from this table.

## Risks
Incorrect static values can break DMA addressing, queue-controller allocation, or PCIe explicit/BAR register access. VF entries intentionally omit PF-only fields, so consumers must not use PF-only fields for VFs.

## Test/Build Signals
Compile signals are references to `nfp_dev_info`. Runtime signals include correct probe banner chip names, correct DMA mask setup by surrounding probe code, and successful BAR configuration using the offsets here.
