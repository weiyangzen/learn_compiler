# Research: sources/linux/drivers/usb/dwc3/dwc3-am62.c

## Purpose
`dwc3-am62.c` is the TI AM62 DWC3 wrapper driver. It programs AM62 USBSS wrapper registers, configures USB2 reference clock selection through syscon, applies a PHY PLL erratum workaround when available, manages wrapper wakeup bits, populates the DWC3 core child, and provides runtime/system PM for wrapper-specific clocks and wake sources.

## Important APIs/Data Structures
`struct dwc3_am62` holds the device, USBSS MMIO base, USB2 ref clock, rate-code index, syscon regmap/offset, VBUS divider setting, wakeup status, and optional PHY register base. Wrapper register constants cover mode valid, wakeup enable/status, VBUS/session status, IRQ status, PHY config, and debug tracking. `dwc3_ti_rate_table[]` maps supported USB2 reference clock rates in KHz to the hardware PLL reference code.

## Control Flow
Probe maps the USBSS resource, gets the `"ref"` clock, calculates a supported rate code, optionally maps the PHY resource for erratum i2409, reads `"ti,vbus-divider"`, and calls `dwc3_ti_init()`. Initialization programs the syscon PHY PLL reference clock, clears the recommended core-voltage bit, applies the PLL LDO ref workaround if `phy_regs` exists, configures the VBUS divider, enables the ref clock, and sets `USBSS_MODE_VALID`.

After wrapper init, probe enables runtime PM, keeps children participating in suspend dependencies, populates OF child devices, enables wakeup capability, sets a 100 ms autosuspend delay, and drops the runtime PM reference. Remove depopulates children, clears mode valid, and disables runtime PM. Suspend configures wakeup bits according to current operational mode, clears wake status, writes a debug marker, and disables the ref clock. Resume detects whether wrapper context was lost using the debug marker, either reinitializes or restores the debug register and clock, disables wake config, and stores wake status.

## Dependencies
The driver depends on platform, OF population, runtime PM, clocks, regmap/syscon, pinctrl, and the local `core.h` role constants. The DWC3 core itself is instantiated as an OF child rather than by direct `dwc3_core_probe()` calls.

## Integration Points
The wrapper’s OF child creation binds the generic `dwc3` core driver. Wakeup logic reads `USBSS_CORE_STAT` and compares the operational mode to DWC3 `GCTL.PrtCapDir` values. System suspend depends on DWC3 core behavior that enables SUSPHY for AM62 before suspend. Device wakeup capability and autosuspend are configured at the wrapper level.

## Risks
Unsupported reference clock rates fail probe. If the syscon phandle or offset is wrong, the PHY PLL reference setup fails before core creation. Optional PHY MMIO absence skips erratum i2409 and may affect affected hardware. Wakeup configuration differs for host and peripheral modes; incorrect `CORE_STAT` interpretation can enable wrong wake sources. The debug marker is used to infer context loss, so unrelated writes to that register would affect resume behavior.

## Test/Build Signals
Build with OF, PM, clk, regmap, and TI AM62 compatible support. Runtime signals include successful `"ti,am62-usb"` probe, child DWC3 core creation, supported ref clock detection, `USBSS_MODE_VALID` set on probe and cleared on remove, wakeup-capable device state, clean autosuspend/resume, and preserved `wakeup_stat` after system wake.
