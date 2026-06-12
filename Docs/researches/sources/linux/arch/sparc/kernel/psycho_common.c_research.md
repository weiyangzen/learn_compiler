# Research: sources/linux/arch/sparc/kernel/psycho_common.c

## Purpose
This file contains the shared runtime support for Psycho-derived SPARC PCI host bridges. It covers streaming-buffer diagnostics, IOMMU error extraction, PCI error interrupt handling, Psycho-style IOMMU initialization, and common PBM metadata initialization.

## Important APIs/Data Structures
- Error/diagnostic helpers: `psycho_check_stc_error()`, `psycho_record_iommu_tags_and_data()`, `psycho_dump_iommu_tags_and_data()`, `psycho_check_iommu_error()`.
- PCI interrupt handling: `psycho_pcierr_intr_other()` and exported `psycho_pcierr_intr()`.
- IOMMU setup: `psycho_iommu_init()`, `psycho_iommu_flush()`.
- PBM initialization: `psycho_pbm_init_common()`.
- Shared state: the global streaming-buffer diagnostic buffers protected by `stc_buf_lock`.

## Control Flow
Streaming-buffer diagnostics temporarily force diagnostic mode, copy error/tag/line state into static buffers, clear hardware entries, restore normal mode, then print decoded diagnostics for sets that showed errors. `psycho_check_iommu_error()` locks the PBM IOMMU, checks translation-error state, clears it, dumps tag/data diagnostics, and always follows with streaming-buffer checks. `psycho_pcierr_intr_other()` handles non-AFSR PCI errors via PCI CSR and config-space status checks. `psycho_pcierr_intr()` is the main IRQ handler: it reads and clears PCI AFSR bits, logs primary and secondary errors, and then invokes IOMMU and PCI-bus scanning helpers for target aborts, master aborts, and parity errors. `psycho_iommu_init()` disables the IOMMU, clears diagnostic state, allocates and programs the IOMMU table, selects a supported TSB size, and reenables translation. `psycho_pbm_init_common()` fills PBM identity, chip-version, PCI ops, and resource-layout metadata.

## Dependencies
- UPA register accessors and ASI-based config-space access from `psycho_common.h`.
- Common PCI/IOMMU support from `pci_impl.h` and `iommu_common.h`.
- NUMA and platform-device metadata.
- Higher-level PCI error scanners like `pci_scan_for_target_abort()`.

## Integration Points
Host-bridge-specific drivers for Psycho-family chips call `psycho_iommu_init()` and `psycho_pbm_init_common()` during bring-up and install `psycho_pcierr_intr()` as the bridge error handler. `prom_irqtrans.c` covers the complementary OF interrupt mapping for these chips, while this file handles live fault reporting and DMA translation setup.

## Risks
The diagnostic paths intentionally probe hardware in ways described as dangerous in comments; they clear tags and line-valid bits after entering diagnostic mode, and misuse could lose dirty streaming-buffer data. Error handling is diagnostic-heavy and explicitly admits the system may already be fatally compromised while tags are being dumped. TSB-size support is intentionally narrow, returning `-EINVAL` outside the supported 64K/128K cases.

## Test/Build Signals
There are no explicit tests. Build signals include exported functions used by multiple host-bridge drivers and dependence on common PCI/IOMMU helpers. Runtime signals are PBM version logs during init, successful DMA translation setup, and meaningful console diagnostics when PCI/IOMMU faults occur.
