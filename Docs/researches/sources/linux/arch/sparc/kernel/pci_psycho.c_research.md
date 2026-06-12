# Research: sources/linux/arch/sparc/kernel/pci_psycho.c

## Purpose
Implements PSYCHO/U2P PCI host-controller support for sparc64. The file handles controller and PBM initialization, shared-IOMMU pairing across sibling PBMs, streaming-buffer setup, PCI bus scanning, and detailed controller/PCI fault handling.

## Important APIs/data structures
- Error handlers: `psycho_ue_intr()`, `psycho_ce_intr()`, plus the external `psycho_pcierr_intr()` declared from shared psycho support.
- `psycho_register_error_handlers()`: wires OF interrupt lines to UE/CE/PCIERR handlers and enables ECC/PCI error bits.
- `pbm_config_busmastering()` and `psycho_scan_bus()`: initialize host bridge cache-line/latency settings and scan the bus.
- `psycho_controller_hwinit()`: enables slot arbitration and programs diagnostic workarounds.
- `psycho_pbm_strbuf_init()`: initializes per-PBM streaming-buffer registers and flush flags.
- `psycho_pbm_init()`, `psycho_find_sibling()`, `psycho_probe()`: PBM construction and sibling sharing logic.

## Control flow
- `psycho_probe()` allocates a PBM, looks for a sibling by `upa-portid`, and shares the sibling’s IOMMU if present; otherwise it allocates a fresh IOMMU.
- Register addresses and PBM-A/B role are derived from OF `reg`. The probe sets `pci_afsr`, `pci_afar`, and `pci_csr` according to the segment.
- `psycho_controller_hwinit()` runs before IOMMU/PBM setup. The first sibling initializes the shared IOMMU with `psycho_iommu_init()` and optionally registers Starfire IRQ translation.
- `psycho_pbm_init()` delegates common PBM setup to `psycho_pbm_init_common()`, configures the streaming buffer, scans the bus, and then registers error IRQs.
- Runtime error interrupts decode controller AFSR/AFAR state, clear latch bits, print diagnostics, and in UE cases interrogate one or both IOMMUs through `psycho_check_iommu_error()`.

## Dependencies
- Shared Psycho helpers in `iommu_common.h` and `psycho_common.h`.
- OF/platform APIs, UPA MMIO accessors, Starfire hooks, and IRQ registration.
- Common PBM helpers from `pci_common.c`.

## Integration points
- Matches `pci108e,8000` via a `platform_driver`.
- Reuses `sun4u` config-space support and common PCI resource parsing.
- Publishes PBMs into `pci_pbm_root` and forms sibling links for dual-PBM controllers.
- Error paths feed into generic PCI status scanners from `pci_common.c`.

## Risks
- Shared IRQ registrations for sibling PBMs deliberately ignore some `request_irq()` results because two PBMs share front-end hardware; that makes partial-failure diagnosis harder.
- Probe depends on OF `reg` and `upa-portid`; missing data aborts initialization.
- Hardware workarounds are encoded as hard-coded diagnostic register changes with sparse justification.
- Streaming buffer and IOMMU behavior rely on shared helper correctness outside this file.

## Test/build signals
- Probe-time messages identify the PBM and later shared common code logs IO/MEM windows.
- Runtime confidence comes from successful bus scan and absence of ECC/PCIERR spam.
- No dedicated self-tests exist; error-handling paths are only exercised on real hardware faults.
