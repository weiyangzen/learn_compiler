# Research: sources/linux/arch/sparc/kernel/pci_schizo.c

## Purpose
Implements SCHIZO, SCHIZO+, and TOMATILLO PCI host-controller support. This is the largest SPARC PCI controller file and owns controller/PBM probing, IOMMU and streaming-buffer setup, bus scanning, and extensive Safari/JBUS, PCI, ECC, and IOMMU diagnostic handling.

## Important APIs/data structures
- Config helper: `schizo_pci_config_mkaddr()`.
- Diagnostic state: static STC error/tag/line buffers protected by `stc_buf_lock`.
- IOMMU/STC diagnostics: `__schizo_check_stc_error_pbm()`, `schizo_check_iommu_error_pbm()`, `schizo_check_iommu_error()`.
- Fault handlers: `schizo_ue_intr()`, `schizo_ce_intr()`, `schizo_pcierr_intr()`, `schizo_safarierr_intr()`.
- Error-registration paths: `tomatillo_register_error_handlers()` and `schizo_register_error_handlers()`.
- Bring-up helpers: `pbm_config_busmastering()`, `schizo_scan_bus()`, `schizo_pbm_strbuf_init()`, `schizo_pbm_iommu_init()`, `schizo_pbm_hw_init()`, `schizo_pbm_init()`.
- Sibling/probe logic: `portid_compare()`, `schizo_find_sibling()`, `__schizo_init()`, `schizo_probe()`.

## Control flow
- Probe matches the chip type from OF compatible data, allocates a PBM plus a per-PBM IOMMU, finds a sibling PBM when applicable, and calls `schizo_pbm_init()`.
- `schizo_pbm_init()` sets chip identity, derives `pbm_regs`/`controller_regs`/optional `sync_reg` from OF `reg`, runs hardware initialization, imports shared PCI resources and bus ranges, initializes the IOMMU, enables the streaming buffer when supported, scans the PCI bus, and registers controller-specific error IRQs.
- Runtime faults follow layered handling:
  - ECC or Safari/JBUS interrupts decode controller error registers and clear latches.
  - PCI error interrupts also inspect host-bus status, recurse into generic device status scanners, and invoke IOMMU diagnostics on target-abort-like conditions.
  - IOMMU and STC diagnostics temporarily enter diagnostic modes, dump tags/data, clear entries, and print detailed state.

## Dependencies
- Shared PBM helpers from `pci_common.c`.
- Linux PCI/IRQ/NUMA subsystems and OF/platform APIs.
- Low-level UPA register access and SPARC IOMMU abstractions.

## Integration points
- Exposed as a `platform_driver` matching `pci108e,a801`, `pci108e,8002`, and `pci108e,8001`.
- Uses `sun4u_pci_ops` for config access.
- Publishes PBMs into `pci_pbm_root` and links siblings for dual-PBM hardware.
- Feeds generic abort/parity scans in `pci_common.c`.

## Risks
- The file contains a large amount of hardware-specific magic, errata workarounds, and diagnostic-mode register manipulation; regressions here would be hard to test without hardware.
- Diagnostic probing explicitly acknowledges that further DVMA traffic can corrupt state while logs are collected.
- Sibling detection for Tomatillo is heuristic (`portid ^ 1`) based on observed topologies.
- Probe inserts the PBM into `pci_pbm_root` early during `schizo_pbm_init()`, so partial initialization failures may be awkward to reason about.

## Test/build signals
- Successful boot prints chip version/revision and shared PCI window logs.
- Error handlers have rich printk coverage, which is the primary runtime diagnostic signal.
- No unit tests exist; correctness depends on boot-time enumeration and real-hardware fault behavior.
