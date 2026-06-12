# Research: sources/linux/drivers/accel/habanalabs/include/gaudi2/asic_reg/pcie_dbi_regs.h

## Purpose
This header is the detailed PCIe DesignWare-style DBI register map for Gaudi2. It covers the standard PCI configuration header, PCIe capability chain, MSI/MSI-X, AER, Gen3/Gen4/16GT features, link equalization, error injection, power management, and many internal controller tuning registers.

## Important APIs/Data Structures
The namespace breaks into standard regions and controller-private regions. Standard configuration space includes `DEVICE_ID_VENDOR_ID_REG`, `STATUS_COMMAND_REG`, `BAR*`, capability pointers, MSI/MSI-X capability registers, AER status/mask/severity, and link/device capability/status registers. Extended capability families include lane margining, LTR, RAS descriptors, data-link feature capability, 16GT capability, and Gen4 margining. Controller-private registers cover port/link control, PHY status/control, AXI/coherency control, MSI-X doorbell RAM control, powerdown control, and debug/status registers.

## Control Flow
The driver-side flow is classical PCIe controller programming: establish config header identity, capability behavior, MSI/MSI-X tables, and link control, then use private DBI windows to tune PHY, ordering, coherency, and debug behavior. Error handling sequences read or clear AER and status registers; validation and debug flows use event counters, time-based analysis, and optional error injection registers.

## Dependencies
This header works closely with `pcie_aux_regs.h`, which exposes sideband control over BARs, LTSSM, resets, and PM, and with `pcie_wrap_regs.h`, which handles wrapper-specific gating and MSI-X gateway behavior. It is usually surfaced through `gaudi2_regs.h`.

## Integration Points
Low-level PCIe controller bring-up, compliance tuning, MSI/MSI-X routing, AER servicing, PHY diagnostics, and advanced debug tooling all integrate through this file. Any software that must reason about the device as a PCIe endpoint will eventually rely on these DBI offsets.

## Risks
This header exposes a huge and semantically mixed space. Using standard config-space registers and private controller knobs inconsistently can create subtle link or enumeration failures. Error injection and PHY control registers are especially risky in production paths, and version-to-version controller differences can make hard-coded assumptions fragile.

## Test/Build Signals
Compile-time signal is only that the macro inventory is available. Runtime confidence comes from successful enumeration, stable link training, correct MSI/MSI-X delivery, sensible AER/status behavior, and coherent reads from link/PHY/debug registers during bring-up and fault analysis.
