# Research: sources/linux/drivers/gpu/drm/msm/hdmi/hdmi_phy_8960.c

## Purpose
Defines the HDMI PHY programming recipe and configuration table for Qualcomm 8960-generation HDMI PHY hardware.

## Important APIs and Data Structures
The exported object is `const struct hdmi_phy_cfg msm_hdmi_phy_8960_cfg`. It references local `hdmi_phy_8960_powerup()` and `hdmi_phy_8960_powerdown()` callbacks, one regulator name (`core-vdda`), and one clock name (`slave_iface`).

## Control Flow
Powerup writes a fixed sequence of analog/PHY register values, ending with `REG_HDMI_8960_PHY_REG3 = 0x20`. Powerdown writes `0x7f` to `REG_HDMI_8960_PHY_REG2`, placing the PHY in a powered-down state. The pixel clock is logged but not used to select different values in this file.

## Dependencies
Depends on `hdmi.h` for `struct hdmi_phy`, `struct hdmi_phy_cfg`, register offsets, and `hdmi_phy_write()`. The common PHY platform driver consumes the config and handles regulator/clock acquisition.

## Integration Points
The common `hdmi_phy.c` OF match table selects this config for `qcom,hdmi-phy-8960`. The common PHY probe also initializes the separate 8960 PLL provider through `msm_hdmi_pll_8960_init()`.

## Risks
The programming sequence is entirely fixed and undocumented in code, so register changes are hardware-sensitive. Since pixclock does not influence the PHY values here, rate-dependent tuning must live in the PLL path or elsewhere. A wrong regulator/clock name breaks probe.

## Test and Build Signals
Build requires 8960 register definitions in `hdmi.h`. Runtime validation should include successful PHY probe, regulator `core-vdda` and clock `slave_iface` lookup, PLL lock through the 8960 PLL driver, and stable HDMI output across common 8960 modes.
