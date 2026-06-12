# Research: sources/linux/drivers/net/pcs/pcs-xpcs-plat.c

## Purpose
This file implements the platform/MMIO front-end for Synopsys DesignWare XPCS, exposing a memory-mapped XPCS register block as an MDIO device consumed by the XPCS core.

## Important APIs/Data Structures
- `struct dw_xpcs_plat` stores platform device, synthetic MDIO bus, direct/indirect register mode, register width, mapped base, and CSR clock.
- MMIO read/write helpers implement Clause 22 and Clause 45 bus operations.
- `xpcs_plat_probe()` initializes resources, runtime PM, MDIO bus, and a single MDIO device.
- OF match entries provide `struct dw_xpcs_info` platform data for generic and PMA-generation-specific compatibles.

## Control Flow
Probe allocates private data, validates `reg-io-width`, selects a `direct` or `indirect` memory resource, verifies resource size, maps it, enables runtime PM and optional CSR clock, creates an MDIO bus whose methods translate MDIO accesses into MMIO reads/writes, then registers one MDIO device at address zero with the platform fwnode and XPCS info as platform data.

## Dependencies
It depends on platform devices, MMIO resources, clocks, runtime PM, MDIO bus/device APIs, OF/property matching, and internal XPCS data declarations.

## Integration Points
This driver lets firmware-described MMIO XPCS blocks use the same `pcs-xpcs.c` core as MDIO-attached blocks. MAC drivers can later find the registered MDIO device by fwnode and create the PCS.

## Risks
Address formatting, page selection, register width, and resource size calculations must match the hardware integration. Runtime PM wraps every register access, so clock enable latency and error paths matter. The source snapshot contains a duplicated assignment in resource sizing, making compile review important.

## Test/Build Signals
Signals include OF binding for all compatible strings, direct and indirect resource modes, 16-bit and 32-bit register width, runtime PM clock toggling, MDIO device registration at address zero, and XPCS core identification through the synthetic bus.
