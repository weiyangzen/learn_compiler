# Research: sources/linux/drivers/accel/habanalabs/include/goya/asic_reg/pcie_aux_regs.h

## Purpose
This header maps the PCIe auxiliary control/status block for Goya. The register set covers controller-side setup that sits beside the main PCIe datapath: BAR aperture programming, bus-master and memory-space enables, payload sizing, power-management state, hot-plug and FLR signaling, DBI access, diagnostics, and RAS status.

## Important APIs/Data Structures
The interface is the `mmPCIE_AUX_*` register namespace. Important clusters are BAR start/limit registers for BAR0-BAR5, capability toggles such as `BUS_MASTER_EN`, `MEM_SPACE_EN`, `MAX_RD_REQ_SIZE`, `MAX_PAYLOAD_SIZE`, `EXT_TAG_EN`, and `RCB`, event enables for hot-plug and FLR, LTSSM and link-up status registers, DBI access registers, the `DIAG_STATUS_BUS_0..28` array, CDM RAS descriptor registers, and PM/L23 request and status registers.

## Control Flow
The implied control flow is typical PCIe bring-up. Firmware or driver code would program BAR apertures and fundamental capability bits first, then release or enable LTSSM, then poll link-up and PM-state registers, and finally rely on diagnostic or RAS registers during error handling. FLR and hot-plug related registers indicate additional event-driven paths where software acknowledges or reacts to function-level reset and slot-side state changes.

## Dependencies
This header is self-contained for addresses but depends on external knowledge of each register’s bit layout, which is not provided here. It also depends on the PCIe controller, PHY init sequencing, DBI access path, and platform reset/power logic around the auxiliary block.

## Integration Points
The BAR and enable registers integrate with PCI enumeration and host-visible memory mapping. LTSSM, link-up, PM, and PME registers integrate with link training and low-power transitions. DBI and diagnostic buses integrate with controller debug code, while the CDM RAS registers integrate with reliability/error reporting paths.

## Risks
Because the file provides addresses only, callers must already know which registers are write-once, sticky, status-only, or edge-sensitive. Misprogrammed BAR ranges or payload limits can break enumeration or performance. PM and FLR registers also carry ordering risk: writes at the wrong stage of reset or link training could leave the endpoint inaccessible or produce misleading status.

## Test/Build Signals
Compilation only proves that the macros exist. Runtime signals include successful enumeration through the programmed BAR windows, expected link-up indications from `SMLH_LINK_UP` and `RDLH_LINK_UP`, coherent PM-state transitions, valid DBI accesses, and meaningful transitions in diagnostic and RAS status registers under PCIe stress or reset tests.
