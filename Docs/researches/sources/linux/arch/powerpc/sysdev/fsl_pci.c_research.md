# Research: sources/linux/arch/powerpc/sysdev/fsl_pci.c

## Purpose
Implements Freescale PCI/PCIe host bridge support for multiple SoC families, covering controller discovery, ATMU inbound/outbound window programming, config-space access quirks, DMA-window setup, PME suspend/resume handling, and machine-check recovery for bad PCI memory loads.

## Important APIs/Data Structures
Key public entry points are `fsl_pcibios_fixup_bus()`, `mpc83xx_add_bridge()`, `fsl_pci_immrbar_base()`, `fsl_pci_mcheck_exception()`, `fsl_pci_assign_primary()`, `fsl_pcibios_fixup_phb()`, and the platform-driver probe. Important helpers include `fsl_add_bridge()`, `setup_pci_atmu()`, `setup_pci_cmd()`, `fsl_pcie_check_link()`, `fsl_indirect_read_config()`, `mpc83xx_pcie_setup()`, `fsl_pci_pme_probe()`, and syscore suspend/resume hooks. Data structures from `fsl_pci.h` model the controller registers, while local `struct mpc83xx_pcie_priv` holds config-space mappings for MPC83xx PCIe.

## Control Flow
Initialization starts with `fsl_pci_assign_primary()` selecting a primary host bridge from OF, then `fsl_pci_init()` registers a syscore PM handler and the platform driver. Probe calls `fsl_add_bridge()` to validate the OF node, allocate a `pci_controller`, map controller registers, choose indirect config access, detect host-vs-agent mode, program command/status registers, process OF ranges, and configure ATMU windows. `setup_pci_atmu()` clears old windows, establishes outbound MEM/IO translations, finds space for CSR and inbound windows, sizes DMA windows based on DRAM and optional `msi-address-64`, and installs 64-bit DMA offset handling or SWIOTLB fallback when needed. MPC83xx has a separate config-mapping path in `mpc83xx_pcie_setup()` and `mpc83xx_pcie_remap_cfg()`. PM support wires PME interrupt handling and sends PME turnoff/exit-L2 messages during syscore suspend/resume before reprogramming ATMUs. On e500, `fsl_pci_mcheck_exception()` can turn some PCI memory machine checks into synthetic load results and skip the faulting instruction.

## Dependencies
Depends on OF resource parsing, generic PowerPC PCI controller code, Freescale SoC helpers, SWIOTLB, syscore PM, IRQ APIs, memblock/DRAM sizing, EDAC error-device registration, and instruction-decoding helpers for machine-check recovery.

## Integration Points
This is the main Freescale PCI host-bridge backend. It integrates with generic PCI enumeration, DMA setup, MSI support through `fsl_pci_immrbar_base()`, EDAC via `add_err_dev()`, suspend/resume through syscore hooks, and platform-specific exception handling.

## Risks
ATMU programming is central and hardware-specific; errors can corrupt all PCI MMIO/DMA traffic. Host/agent-mode detection, link-state quirks, and several SoC errata paths are all fragile. The machine-check recovery code only handles specific load opcodes and could hide or mishandle broader faults if extended carelessly.

## Test/Build Signals
Build depends on Freescale PCI support and target-family symbols. Runtime success includes host-bridge discovery logs, sane inbound/outbound window configuration, working DMA/PCI enumeration, and PME resume behavior. Failure signals include missing OF ranges, no-link flags, ATMU resource exhaustion warnings, SWIOTLB fallback messages, and PCI machine-checks that are not recoverable.
