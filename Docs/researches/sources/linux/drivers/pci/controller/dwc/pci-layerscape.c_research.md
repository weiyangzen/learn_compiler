# Research: sources/linux/drivers/pci/controller/dwc/pci-layerscape.c

## Purpose
This file is the Layerscape DesignWare PCIe root-complex glue driver. It handles SoC-specific PF LUT access, bridge cleanup, message TLP filtering, outbound error response behavior, PME Turn Off, and noirq suspend/resume sequences that move the link into and out of L2.

## Important APIs/Data Structures
`struct ls_pcie` holds the generic DWC pointer, matched `struct ls_pcie_drvdata`, PF LUT base, optional SCFG regmap, controller index, and endianness flag. `struct ls_pcie_drvdata` selects PF LUT offset, host ops, L2-exit function, and PM/SCFG support. Host ops variants include `ls_pcie_host_ops`, `ls1021a_pcie_host_ops`, and `ls1043a_pcie_host_ops`.

The file has register helpers `ls_pcie_pf_lut_readl()` and `ls_pcie_pf_lut_writel()` to abstract big-endian PF LUT access. PM helpers program either PF LUT `LS_PCIE_PF_MCR` or SoC SCFG bits, depending on compatible data.

## Control Flow
`ls_pcie_probe()` allocates state, maps the `regs` resource into `pci->dbi_base`, sets `pf_lut_base`, optionally resolves `fsl,pcie-scfg`, verifies the controller presents as a PCI bridge, stores drvdata, and calls `dw_pcie_host_init()`.

During generic host initialization, `ls_pcie_host_init()` sets bridge slave error forwarding, clears the multifunction bit under DBI RO-write enable, and drops non-vendor message TLPs. Suspend uses `dw_pcie_suspend_noirq()` when PM is supported. Resume first runs the compatible-specific `exit_from_l2()` hook and then calls `dw_pcie_resume_noirq()`.

## Dependencies
The driver depends on platform resources, OF match data, PCI host bridge support, DWC host APIs, syscon/regmap for SCFG-backed PM control, polling helpers, and Linux PM ops. Compatible strings distinguish LS1021A, LS1043A, and the common Layerscape PF LUT layout.

## Integration Points
It integrates with `dw_pcie_host_init()`, `dw_pcie_host_deinit()`, `dw_pcie_suspend_noirq()`, and `dw_pcie_resume_noirq()`. Its `.pme_turn_off` host callback gives the generic DWC suspend path a platform-specific PME Turn Off implementation. Removal delegates teardown to `dw_pcie_host_deinit()`.

## Risks
The probe refuses non-bridge header types, so DT bindings must target the RC instance correctly. PM sequencing is SoC-specific: LS1021A and LS1043A use different SCFG/PF LUT mechanisms, while common Layerscape uses PF MCR bits and polling. Timeout handling in PME/L2 exit logs errors but may leave the link in an ambiguous state. Incorrect PF LUT endianness or offset will break PM and init quirks.

## Test/Build Signals
Build with module support and system sleep PM enabled. Runtime signals include bridge header detection, `dw_pcie_host_init()` success, `PME_Turn_off timeout` or `L2 exit timeout` absence during suspend/resume, restored link after noirq resume, and clean `dw_pcie_host_deinit()` on platform removal.
