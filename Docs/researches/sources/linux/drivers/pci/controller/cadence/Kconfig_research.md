# Research: sources/linux/drivers/pci/controller/cadence/Kconfig

## Purpose
This Kconfig file defines Cadence-based PCIe controller support. It separates reusable Cadence core, host, endpoint, platform, TI J721E, Sophgo SG2042, and CIX SKY1 options while selecting the proper host or endpoint infrastructure.

## Important APIs and Data Structures
- Core symbols: `PCIE_CADENCE`, `PCIE_CADENCE_HOST`, `PCIE_CADENCE_EP`, and `PCIE_CADENCE_PLAT`.
- User-visible platform modes: `PCIE_CADENCE_PLAT_HOST` and `PCIE_CADENCE_PLAT_EP`.
- SoC/vendor symbols: `PCI_SKY1_HOST`, `PCIE_SG2042_HOST`, `PCI_J721E`, `PCI_J721E_HOST`, and `PCI_J721E_EP`.
- Host selections include `IRQ_DOMAIN`, `PCIE_CADENCE_HOST`, and sometimes `PCI_ECAM`; endpoint selections include `PCI_ENDPOINT` and `PCIE_CADENCE_EP`.

## Control Flow
Selecting a user-visible host option pulls in the common Cadence host stack and any platform wrapper. Selecting endpoint options requires `PCI_ENDPOINT` and pulls in the endpoint core. `PCI_J721E` is a common hidden symbol selected by either J721E host or endpoint modes and conditionally selects the relevant Cadence host/endpoint core.

## Dependencies
The whole menu depends on `PCI`. Most entries depend on `OF`; endpoint entries also depend on `PCI_ENDPOINT`. SoC-specific entries depend on architecture symbols such as `ARCH_CIX`, `ARCH_SOPHGO`, or `ARCH_K3`, with `COMPILE_TEST` alternatives.

## Integration Points
The selected symbols map to objects in `controller/cadence/Makefile`, including common core modules, host and endpoint modules, platform wrappers, and SoC-specific drivers. These drivers integrate with PCI host enumeration and PCI endpoint frameworks.

## Risks
The split between hidden core symbols and user-visible platform/SoC symbols must remain consistent; missing selects can build a wrapper without common code or vice versa. Host/endpoint dual-mode SoCs need careful dependency handling to avoid requiring endpoint support for host-only builds. `PCI_SKY1_HOST` selects `PCI_ECAM`, which affects config access expectations.

## Test and Build Signals
Validate host-only, endpoint-only, and both-mode Cadence builds; OF-disabled configs should hide dependent options. `COMPILE_TEST` for CIX, Sophgo, and K3 paths should compile the selected object sets from the Cadence Makefile. Kconfig dependency warnings around `PCI_ENDPOINT` and `OF` are important signals.
