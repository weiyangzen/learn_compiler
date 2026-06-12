# Research: sources/linux/drivers/phy/renesas/phy-rcar-gen3-pcie.c

## Purpose
This file implements the Renesas R-Car Gen3 PCIe PHY driver for R8A77980. It exposes a generic PHY that controls the PCIe PHY power-down bit in a PHY control register.

## Important APIs/Data Structures
- `struct rcar_gen3_phy` stores the generic PHY, spinlock, and MMIO base.
- `rcar_gen3_phy_pcie_modify_reg()` is the synchronized register update helper.
- PHY ops are `r8a77980_phy_pcie_power_on` and `r8a77980_phy_pcie_power_off`.
- `PHY_CTRL_PHY_PWDN` is the key power-down bit in the R8A77980 `PHY_CTRL` register.

## Control Flow
Probe requires device-tree instantiation, maps MMIO, allocates state, initializes the spinlock, enables runtime PM, creates the PHY, stores driver data, and registers `of_phy_simple_xlate`. On errors after runtime PM enable, it disables runtime PM. Remove disables runtime PM.

Power-on clears the PHY power-down bit under spinlock. Power-off sets the power-down bit under spinlock. There are no init/exit operations.

## Dependencies
- Linux platform, generic PHY, runtime PM, OF, spinlock, and MMIO APIs.
- Device-tree compatible: `renesas,r8a77980-pcie-phy`.
- Requires a memory resource containing `PHY_CTRL` at offset `0x4000`.

## Integration Points
- PCIe controller consumers request the PHY through `of_phy_simple_xlate`.
- Runtime PM is enabled so phy-core can manage PM for the PHY device.
- The driver is intentionally narrow: it only toggles power state, leaving clocks/resets to surrounding platform code or consumers.

## Risks
- No clock or reset handling is present; integration must ensure those resources are managed elsewhere.
- Only R8A77980 compatible is supported; applying it to another Gen3 SoC with a different register layout would be unsafe.
- There is no status polling after power-on, so hardware readiness must be inferred by the PCIe controller.

## Test/Build Signals
- Build signal: `CONFIG_PHY_RCAR_GEN3_PCIE` should compile this file.
- Probe signal: DT node and MMIO resource must exist; PHY provider registration should succeed.
- Runtime signal: power-on should clear `PHY_CTRL_PHY_PWDN`, power-off should set it.
- PCIe signal: link training should succeed after the consumer powers on the PHY.
