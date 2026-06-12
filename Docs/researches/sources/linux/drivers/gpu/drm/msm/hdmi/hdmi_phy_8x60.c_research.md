# Research: sources/linux/drivers/gpu/drm/msm/hdmi/hdmi_phy_8x60.c

## Purpose
Defines power-up and power-down register sequences for 8x60-generation msm HDMI PHY hardware.

## Important APIs and Data Structures
The exported object is `const struct hdmi_phy_cfg msm_hdmi_phy_8x60_cfg`. It references `hdmi_phy_8x60_powerup()` and `hdmi_phy_8x60_powerdown()`, one regulator (`core-vdda`), and one clock (`slave_iface`).

## Control Flow
Powerup sets de-serializer delay, selects output swing based on a special 27 MHz pixel-clock case, walks the PHY from full powerdown through power generator and PLL power enable, enables PLL lock detection and retiming, powers drivers, enables receive sense, clears several PHY registers, and forces lock. Powerdown asserts/deasserts controller PHY reset, turns off drivers, disables PLL, and powers down the PHY while keeping receive sense enabled.

## Dependencies
Depends on `hdmi.h` register definitions and `hdmi_phy_write()`, plus `udelay()` for powerdown timing. Common resource acquisition is handled by `hdmi_phy.c`.

## Integration Points
Selected by the common PHY OF table for `qcom,hdmi-phy-8660`. This generation does not initialize a common-clock PLL provider through `hdmi_phy.c`, so mode clock handling must come from other platform clock wiring.

## Risks
The 27 MHz special case is a narrow mode-dependent tuning knob; other low-rate modes use the generic swing. Power sequencing has tightly ordered register writes with small delays. Forced lock can hide marginal PLL behavior. Lack of PLL provider support means changes must account for platform-specific clock topology.

## Test and Build Signals
Build requires 8x60 register definitions. Runtime validation should check HDMI bring-up at 27 MHz and non-27 MHz modes, PHY reset/powerdown balance, RX-sense behavior after powerdown, and absence of HPD regressions.
