# Research: sources/linux/drivers/pci/controller/dwc/pcie-designware-host.c

## Purpose
This file is the generic DesignWare PCIe root-complex host implementation. It allocates host bridges, parses resources, sets up MSI domains, maps config space, programs outbound/inbound iATUs, initializes root-port configuration, probes the PCI hierarchy, handles debugfs/eDMA setup, and provides noirq suspend/resume.

## Important APIs/Data Structures
The main state is `struct dw_pcie_rp`, embedded in `struct dw_pcie`. Important exported APIs include `dw_pcie_host_init()`, `dw_pcie_host_deinit()`, `dw_pcie_setup_rc()`, `dw_pcie_msi_host_init()`, `dw_pcie_msi_init()`, `dw_pcie_allocate_domains()`, `dw_pcie_free_msi()`, `dw_pcie_own_conf_map_bus()`, `dw_pcie_suspend_noirq()`, and `dw_pcie_resume_noirq()`.

PCI ops tables cover own-root config access, downstream iATU-backed config access, and ECAM access. MSI support uses a parent irq domain, `dw_pci_msi_bottom_irq_chip`, bitmap allocation, and chained MSI handlers.

## Control Flow
`dw_pcie_host_init()` initializes the root-port lock, allocates a `pci_host_bridge`, obtains config/DBI/iATU resources, runs glue `.init`, configures MSI using either glue `.msi_init` or generic iMSI-RX, detects DWC version/iATU/lane width/eDMA, optionally reserves MSG TLP space, calls `dw_pcie_setup_rc()`, starts and waits for the link, probes the host bridge, runs glue `.post_init`, and creates debugfs.

`dw_pcie_setup_rc()` enables DBI RO writes, runs common DWC setup, initializes MSI hardware, programs RC BARs, interrupt pin, bus numbers, command register, L1SS hiding, equalization presets, and iATU windows, then programs root-port class. Suspend sends PME Turn Off through glue or generic MSG TLP, waits for L2 when appropriate, stops link, and deinitializes glue. Resume reruns glue init, RC setup, link start/wait, and post-init.

## Dependencies
The file depends on PCI core host bridge APIs, PCI ECAM, IRQ/MSI domains, OF PCI parsing, DWC common helpers, eDMA, debugfs, and glue-provided `dw_pcie_host_ops`.

## Integration Points
Every DWC RC glue driver in this subset ultimately calls `dw_pcie_host_init()`. Glue drivers can override init/deinit/post-init/MSI/PME behavior, provide custom config ops, set ECAM/native ECAM flags, or request MSG TLP support. The generic common file supplies iATU, link, eDMA, and resource helpers used here.

## Risks
MSI setup has multiple modes: external MSI parent, glue MSI init, or generic iMSI-RX. Wrong DT properties can select the wrong path. iATU window exhaustion can leave only partial memory/IO coverage; the code fails rather than partially mapping. Config accesses guard against link-down but remain racy if the link drops after the check. The source snapshot contains apparent stray braces and duplicated text/declarations, especially around MSI init and host init, which are build-risk signals.

## Test/Build Signals
Build with MSI, SMP, ECAM, PM sleep, and multiple glue drivers. Runtime signals include IRQ domain creation, MSI vector allocation/free, correct config-space access for root and child buses, iATU logs with expected window counts/alignment, `pci_host_probe()` success, debugfs creation, suspend/resume link restoration, and no timeout from link wait except expected no-device cases.
