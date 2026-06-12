# Research: sources/linux/drivers/pci/controller/cadence/pcie-cadence-host-common.c

## Purpose
This file provides shared Cadence root complex helpers for link wait/retrain and inbound DMA range mapping. It is architecture-neutral across the legacy LGA and newer HPA host implementations, with hardware-specific inbound BAR programming supplied as a callback.

## Important APIs and Data Structures
`bar_max_size[]` defines maximum inbound coverage for `RP_BAR0`, `RP_BAR1`, and `RP_NO_BAR`. Exported helpers include `cdns_pcie_host_training_complete()`, `cdns_pcie_host_wait_for_link()`, `cdns_pcie_retrain()`, `cdns_pcie_host_start_link()`, BAR selection helpers, `cdns_pcie_host_dma_ranges_cmp()`, `cdns_pcie_host_bar_config()`, and `cdns_pcie_host_map_dma_ranges()`. The callback type is declared in `pcie-cadence-host-common.h`.

## Control Flow
Link startup first polls a caller-provided link-up function. If `quirk_retrain_flag` is set, it checks whether the link trained at 2.5 GT/s despite higher capability, sets the retrain bit, waits for training to clear, and polls link-up again. DMA range mapping sorts bridge `dma_ranges` from largest to smallest. Each range is fitted into the smallest available inbound BAR that can contain it, or split across the largest available BARs until covered. If no `dma-ranges` are present, the code configures `RP_NO_BAR` from address zero using `cdns,no-bar-match-nbits` or a default 32-bit aperture.

## Dependencies
The implementation depends on Linux PCI host bridge resource lists, OF helpers, `list_sort()`, jiffies timeout logic, and Cadence root-port config access helpers from `pcie-cadence.h`. Hardware register programming is delegated to host-specific callbacks such as `cdns_pcie_host_bar_ib_config()` or the HPA variant.

## Integration Points
`pcie-cadence-host.c` and `pcie-cadence-host-hpa.c` both call `cdns_pcie_host_map_dma_ranges()` and `cdns_pcie_host_start_link()`. Platform wrappers set the quirk flags in `struct cdns_pcie_rc`.

## Risks
BAR allocation is stateful through `rc->avail_ib_bar`; resume paths must reset availability before remapping. `size` is used with power-of-two BAR assumptions in hardware callbacks, so malformed resource sizes can create unexpected apertures. Lack of `dma-ranges` causes a broad default inbound mapping, which may be undesirable on systems needing tighter DMA isolation.

## Test and Build Signals
This file builds with Cadence host support and is linked into host drivers. Tests should cover no-`dma-ranges` fallback, multiple DMA ranges requiring split BARs, retrain quirk success and timeout, and host resume reinitialization.
