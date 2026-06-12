# Research: sources/linux/arch/powerpc/sysdev/fsl_msi.c

## Purpose
Implements Freescale MSI support across MPIC, IPIC, and paravirtual VMPIC backends, including hwirq allocation, MSI message composition, cascade interrupt handling, and automatic installation into PCI host controllers.

## Important APIs/Data Structures
Global MSI banks live in `msi_head`. Per-bank state is `struct fsl_msi`, with backend traits supplied by `struct fsl_msi_feature`. Core functions are `fsl_setup_msi_irqs()`, `fsl_teardown_msi_irqs()`, `fsl_compose_msi_msg()`, `fsl_msi_cascade()`, `fsl_msi_setup_hwirq()`, `fsl_of_msi_probe()`, and `fsl_of_msi_remove()`. The MSI IRQ domain uses `fsl_msi_chip`.

## Control Flow
At `subsys_initcall`, the platform driver binds MSI controller nodes. Probe allocates a bank object and linear IRQ domain, maps controller registers unless running on VMPIC, captures feature/endianness quirks, initializes the full bitmap as reserved, and then releases aligned blocks of hwirqs by wiring each shared MSIR register to a Linux cascade IRQ via `fsl_msi_setup_hwirq()`. Once the bank is on `msi_head`, the code installs `setup_msi_irqs`/`teardown_msi_irqs` into every PCI host bridge unless another MSI driver already owns them. Device MSI setup iterates unassociated MSI descriptors, optionally filters banks by `fsl,msi` phandle, allocates one hwirq per vector, creates a Linux mapping, attaches the descriptor, and writes the MSI message. Parent interrupt delivery goes through `fsl_msi_cascade()`, which reads the active MSIR bits and dispatches each asserted subinterrupt into the domain.

## Dependencies
Depends on PCI/MSI core APIs, OF address/IRQ parsing, `msi_bitmap`, platform driver infrastructure, Freescale hypervisor MSI calls for VMPIC, and `fsl_pci_immrbar_base()` to locate MSIIR when no 64-bit property overrides it.

## Integration Points
Integrates directly with Freescale PCI host bridges by populating their MSI controller ops and with OF-described MSI controller nodes on MPIC/IPIC/VMPIC systems.

## Risks
This code coordinates several address/layout variants and a documented MPIC v2.0 endian erratum. Mistakes in shift values, `msi-available-ranges` validation, or backend selection will cause silent interrupt misrouting. The probe path mutates all host-bridge MSI ops globally and refuses coexistence with a different MSI driver.

## Test/Build Signals
Built when `CONFIG_PCI_MSI` and PowerPC MSI bitmap support select it. Runtime signals include successful MSI controller probe, populated cascade IRQs, correct MSI message address/data pairs, and working PCI MSI/MSI-X delivery. Explicit warnings cover malformed available ranges, invalid `fsl,msi` phandles, or the PIC1 erratum blocking plain MSI.
