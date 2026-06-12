# Research: sources/linux/include/linux/phy/phy-common-props.h

## Purpose
`phy-common-props.h` declares helpers for reading common firmware-described PHY polarity properties.

## Important APIs/Data Structures
- `phy_get_rx_polarity()` and `phy_get_tx_polarity()` read supported/default-aware RX/TX polarity configuration for a named mode.
- `phy_get_manual_rx_polarity()` and `phy_get_manual_tx_polarity()` read explicitly manual RX/TX polarity settings.
- Each function takes a `struct fwnode_handle`, mode name, and output value pointer as applicable.

## Control Flow
PHY providers call these helpers during probe or mode setup to parse firmware node properties. The helpers return an error on unsupported or malformed settings and write the selected polarity to the output pointer on success.

## Dependencies
The header depends on `dt-bindings/phy/phy.h` for common polarity constants and forward-declares `struct fwnode_handle`.

## Integration Points
It bridges firmware property descriptions, device tree bindings, ACPI-style fwnodes, and generic PHY drivers that need consistent RX/TX lane polarity handling.

## Risks
Incorrect `supported` or `default_val` values can accept an unsupported polarity or mask a board description error. Callers must honor the `__must_check` return value to avoid using an uninitialized or invalid output.

## Test/Build Signals
Build signals are PHY drivers including the header and linking the helper implementation. Runtime validation should cover firmware nodes with default, explicit, manual, unsupported, and missing polarity properties.
