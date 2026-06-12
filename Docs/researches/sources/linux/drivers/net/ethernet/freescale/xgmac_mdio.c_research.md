# Research: sources/linux/drivers/net/ethernet/freescale/xgmac_mdio.c

## Purpose
Implements a platform MDIO bus driver for Freescale/NXP QorIQ 10G XGMAC/FMan MDIO controllers. It supports Clause 22 and Clause 45 reads/writes, configurable register endianness, MDC clock programming, optional preamble suppression, and ACPI or device-tree bus registration.

## Important APIs/Data Structures
- `struct tgec_mdio_controller` maps the controller's MDIO status, control, data, and address registers.
- `struct mdio_fsl_priv` stores the mapped controller, optional clock, requested MDC frequency, endian mode, and erratum flags.
- `xgmac_mdio_read_c22()`, `xgmac_mdio_write_c22()`, `xgmac_mdio_read_c45()`, and `xgmac_mdio_write_c45()` are assigned to `struct mii_bus`.
- `xgmac_mdio_match` and `xgmac_acpi_match` match `fsl,fman-xmdio`, `fsl,fman-memac-mdio`, and ACPI `NXP0006`.

## Control Flow
Probe obtains the memory resource, allocates an `mii_bus` with private state, maps the controller without claiming the wider FMan resource, sets endianness and erratum flags from firmware properties, applies preamble and MDC frequency configuration, and registers the MDIO bus through OF or ACPI helpers. C22 operations clear the ENC bit and use the low register number as device address. C45 operations set ENC, write the register address, then perform the data phase. Reads optionally disable local IRQs for erratum A009885 so data is read quickly after busy clears, and erratum A011043 changes how read-error status is interpreted.

## Dependencies
Uses Linux platform driver, `mii_bus`, OF/ACPI MDIO registration, `device_property_*`, clock APIs, MMIO helpers, and PHY/MDIO core definitions.

## Integration Points
Registers a named MDIO bus, allowing Ethernet MAC drivers and PHY devices described below the MDIO node to attach. The `clock-frequency`, `little-endian`, `suppress-preamble`, `fsl,erratum-a009885`, and `fsl,erratum-a011043` firmware properties directly influence bus behavior.

## Risks
Wait loops are fixed-count `cpu_relax()` loops rather than time-based sleeps, so behavior depends on CPU speed and controller latency. Invalid `clock-frequency` or missing input clock fails probe when the property is present. Erratum A009885 temporarily disables local interrupts around reads, which must remain very short. Endianness is property-driven; a wrong firmware description makes every register access wrong.

## Test/Build Signals
Build requires OF/ACPI MDIO helpers and platform driver support. Runtime signals include successful bus registration, PHY scan/read/write over C22 and C45, correct behavior with both endian modes, MDC divider programming within range, preamble suppression when requested, timeout diagnostics on a stuck busy bit, and ACPI/DT match-table autoloading.
