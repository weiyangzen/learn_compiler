# Research: sources/linux/drivers/phy/amlogic/phy-meson-axg-pcie.c

## Purpose
This driver exposes the Amlogic AXG PCIe PHY digital control block as a generic PHY. It programs a small PCIe control register, coordinates reset lines, and delegates shared analog power/reset work to an `analog` PHY.

## Important APIs/Data Structures
`struct phy_axg_pcie_priv` holds the exported PHY, analog PHY, regmap, and reset array. `phy_axg_pcie_ops` implements `.init`, `.exit`, `.power_on`, `.power_off`, and `.reset`. `MESON_PCIE_REG0` contains clock, port selection, and powerdown fields.

## Control Flow
Probe maps the register resource, creates a regmap, acquires an exclusive reset-control array, gets the named `analog` PHY, creates the generic PHY, and registers `of_phy_simple_xlate`. Init initializes the analog PHY, writes `MESON_PCIE_PHY_INIT` for two x1 ports and common ref clock, then pulses reset. Power-on powers the analog PHY and clears `MESON_PCIE_POWERDOWN`. Power-off powers off the analog PHY and sets the powerdown bit. Reset first resets the analog PHY, then asserts and deasserts the local reset with 500 microsecond delays.

## Dependencies
The file depends on generic PHY, regmap MMIO, reset-control arrays, and `dt-bindings/phy/phy.h`. It needs an external analog PHY provider named `analog`.

## Integration Points
The OF compatible is `amlogic,axg-pcie-phy`. PCIe host/controller code consumes this PHY through the generic PHY framework and can request reset or power transitions.

## Risks
Like the AXG analog driver, this file uses `devm_kmalloc()` without explicit zeroing for the private structure. Power-off returns immediately if analog power-off fails and then skips local powerdown, which preserves error reporting but may leave the digital state unchanged. The register initialization assumes the `TWO_X1` and common reference clock layout.

## Test/Build Signals
Build signal is successful compilation with Amlogic PHY configs. Runtime signals are PCIe link training after init/power-on, clean reset toggles, and no failures from analog PHY operations or reset-control acquisition.
