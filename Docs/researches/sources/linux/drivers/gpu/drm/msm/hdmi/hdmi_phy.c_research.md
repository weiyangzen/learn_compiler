# Research: sources/linux/drivers/gpu/drm/msm/hdmi/hdmi_phy.c

## Purpose
Implements the common platform driver for msm HDMI PHY instances. It maps PHY registers, acquires regulators and clocks from per-generation configuration, initializes generation-specific PLL providers, and exposes common resource enable/disable and powerup/powerdown wrappers.

## Important APIs and Data Structures
Key public helpers are `msm_hdmi_phy_resource_enable()`, `msm_hdmi_phy_resource_disable()`, `msm_hdmi_phy_powerup()`, `msm_hdmi_phy_powerdown()`, `msm_hdmi_phy_driver_register()`, and `msm_hdmi_phy_driver_unregister()`. `struct hdmi_phy` owns MMIO, platform device, regulator bulk array, clock array, and `struct hdmi_phy_cfg`. `msm_hdmi_phy_pll_init()` dispatches to PLL init functions for 8960, 8996, and 8998 PHY types.

## Control Flow
Probe allocates `struct hdmi_phy`, retrieves `hdmi_phy_cfg` from device-tree match data, maps `hdmi_phy`, initializes regulators/clocks, enables runtime PM, temporarily enables resources, initializes the matching PLL provider if supported, disables resources, and stores driver data. Resource enable resumes runtime PM, enables regulators, then prepares clocks. Disable unwinds clocks in reverse order, disables regulators, and runtime-suspends. Register/unregister functions add or remove the platform driver.

## Dependencies
Depends on device tree match data, platform driver core, regulator bulk APIs, clock APIs, runtime PM, `msm_ioremap()`, `msm_clk_get()`, and per-generation `msm_hdmi_phy_*_cfg` objects from sibling files.

## Integration Points
HDMI controller code retrieves this PHY platform data for power sequencing and PLL clock use. The OF compatible table binds several Qualcomm HDMI PHY generations to the appropriate `hdmi_phy_cfg`. Common resource helpers are called around HDMI mode enable/disable.

## Risks
`msm_hdmi_phy_resource_enable()` returns immediately on regulator failure without runtime PM put, so callers must handle probe errors carefully. Clock enable failure logs but continues the loop and returns the last failure, which may leave earlier clocks enabled until explicit disable. PLL initialization requires resources to be enabled during probe. Unsupported PLL types intentionally return success, so users of 8x60/8x74 must not expect a CCF PLL provider from this file.

## Test and Build Signals
Build requires HDMI PHY generation configs and CCF/regulator/runtime PM APIs. Probe logs should show successful MMIO mapping, regulator/clock acquisition, PLL provider registration where applicable, and no `EPROBE_DEFER` loops. Runtime tests should validate resource enable/disable balance, compatible matching, and clock provider availability for 8960/8996/8998.
