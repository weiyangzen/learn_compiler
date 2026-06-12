# Research: sources/linux/arch/sparc/kernel/pci_sabre.c

## Purpose
Provides Sabre/Hummingbird PCI host-controller support. It owns Sabre-specific ECC and PCI error handling, APB bridge initialization, Sabre register-space setup, IOMMU initialization, and the single-controller probe flow.

## Important APIs/data structures
- `sabre_ue_intr()` / `sabre_ce_intr()`: decode and clear Sabre DMA/ECC error status.
- `sabre_register_error_handlers()`: requests PCIERR/UE/CE IRQs and enables controller error reporting.
- `apb_init()`: configures the subordinate Simba/APB bridge for SERR, parity, mastering, latency timers, and bridge-control bits.
- `sabre_scan_bus()`: enforces the single-controller assumption, scans the bus, remembers the root bus, initializes APB, then registers errors.
- `sabre_pbm_init()` and `sabre_probe()`: shared/common PBM initialization glue plus Sabre-specific register and IOMMU setup.

## Control flow
- `sabre_probe()` detects Hummingbird variants either from OF match data or CPU node names, allocates PBM/IOMMU state, maps controller/config space from OF `reg`, clears interrupt clear registers, enables baseline PCI control bits, parses `virtual-dma`, and initializes the IOMMU with `psycho_iommu_init()`.
- It then calls `sabre_pbm_init()`, which leverages `psycho_pbm_init_common()`, sets error-register pointers, and scans the bus.
- `sabre_scan_bus()` sets 33/66 MHz capability rules based on Hummingbird/APB topology, rejects multiple Sabre controllers, calls `pci_scan_one_pbm()`, runs `apb_init()`, and finally enables error interrupts.
- Error interrupts log controller-specific detail and, for UE, ask `psycho_check_iommu_error()` to inspect the IOMMU.

## Dependencies
- Shared Psycho/IOMMU helpers from `iommu_common.h` and `psycho_common.h`.
- OF/platform APIs, UPA register access, and Linux PCI core.
- Common config access via `sun4u_pci_ops`.

## Integration points
- Registered as a `platform_driver` matching `pci108e,a001` and `pci108e,a000`.
- Publishes its PBM in `pci_pbm_root`.
- Shares generic PBM resource parsing and error scanners from `pci_common.c`.

## Risks
- The driver explicitly does not support multiple Sabre controllers and will log an error then stop scanning additional ones.
- Hummingbird detection is firmware/CPU-name heuristic based.
- Error IRQ layout assumptions depend on parent-node wiring for Sabre versus Hummingbird.
- I/O resource remapping and APB setup are narrowly tailored to Sun bridge devices.

## Test/build signals
- Probe logs and shared PCI resource printk output indicate successful bring-up.
- Runtime correctness is visible through APB-configured secondary bridge behavior and working Sabre error IRQs.
- No standalone tests exist; most validation is platform boot and PCI enumeration.
