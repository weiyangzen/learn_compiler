# Research: sources/linux/drivers/pci/controller/dwc/pcie-visconti.c

## Purpose
This file implements the Toshiba Visconti PCIe root-complex glue driver for a DesignWare controller. It programs Visconti ULREG, SMU, and MPU registers for RC mode, reset and PHY initialization, LTSSM control, interrupt masking, and address fixup.

## Important APIs and Data Structures
`struct visconti_pcie` embeds `struct dw_pcie` and stores ULREG, SMU, and MPU MMIO bases plus reference, core, and auxiliary clocks. `dw_pcie_ops` provides `.cpu_addr_fixup`, `.link_up`, `.start_link`, and `.stop_link`. `visconti_pcie_host_ops` provides SoC-specific host initialization.

## Control Flow
Probe allocates state, assigns DesignWare ops, maps named resources `ulreg`, `smu`, and `mpu`, gets three clocks, stores driver data, and calls `visconti_add_pcie_port()`. Host init enables SMU clock bits, releases resets, selects RC mode, controls PERST#, waits for PHY SRAM initialization, marks SRAM external load done, and waits for core reset deassertion. Link start enables LTSSM, polls for L0, masks event interrupts, and if the DWC link is up enables MPU access. Link stop disables LTSSM and disables MPU access.

## Dependencies
The file depends on DesignWare host support, platform MMIO resources by name, clock APIs, iopoll helpers, PCI core definitions, and Visconti-specific register layout. It includes `../../pci.h` for shared PCI definitions.

## Integration Points
It binds to `toshiba,visconti-pcie`. The DesignWare host framework performs root-port setup and enumeration after this file initializes the SoC blocks. The `cpu_addr_fixup` callback translates CPU addresses by masking with the inverse of `pp->io_base`, matching the SoC bus offset behavior documented in the file.

## Risks
The driver retrieves clocks but does not explicitly prepare/enable the Linux clock objects in this file, relying on SMU register programming or external clock state. Link start uses a 100 ms poll for L0 and fails if training takes longer. The address fixup depends on DT `io_base` semantics and could mis-map outbound windows if ranges change.

## Test and Build Signals
Build signals include DWC host symbols and platform clock/MMIO support. Runtime signals include successful named resource mapping, host init polls for PHY/core readiness succeeding, link-up via `PCIE_UL_S_L0`, MPU enable after link-up, and device enumeration behind the root complex.
