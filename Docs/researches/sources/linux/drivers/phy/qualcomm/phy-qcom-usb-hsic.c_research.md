# Research: sources/linux/drivers/phy/qualcomm/phy-qcom-usb-hsic.c

## Purpose
This file implements a Qualcomm ULPI HSIC PHY driver. It enables HSIC-specific clocks, configures ULPI HSIC calibration registers, selects pinctrl default state, enables HSIC mode, and disables auto-resume.

## Important APIs/Data Structures
- `struct qcom_usb_hsic_phy` stores the ULPI device, generic PHY, pinctrl handle, and three clocks: `phy`, `cal`, and `cal_sleep`.
- PHY ops are `qcom_usb_hsic_phy_power_on` and `qcom_usb_hsic_phy_power_off`.
- Key ULPI offsets are `ULPI_HSIC_CFG` and `ULPI_HSIC_IO_CAL`.

## Control Flow
Probe allocates state, gets pinctrl and all required clocks, creates the generic PHY, attaches driver data, and registers an OF PHY provider.

Power-on enables the three clocks in order, programs periodic IO calibration interval and enable bits, selects the default pinctrl state, enables HSIC mode via `ULPI_SET(ULPI_HSIC_CFG)`, and clears `ULPI_IFC_CTRL_AUTORESUME`. Error paths disable already-enabled clocks. Power-off disables the clocks in reverse-like order.

## Dependencies
- Linux ULPI bus/driver, ULPI regs, PHY framework, pinctrl, delay, and clock APIs.
- Device-tree compatible: `qcom,usb-hsic-phy`.
- DT must provide pinctrl default state and clocks named `phy`, `cal`, and `cal_sleep`.

## Integration Points
- Registered as a ULPI driver and exposed to consumers through `of_phy_simple_xlate`.
- Pinctrl integration switches pads into HSIC function before enabling HSIC mode.
- USB controller power sequencing calls the PHY power operations.

## Risks
- Pinctrl state lookup is deferred until power-on, so DT pinctrl errors appear at runtime rather than probe.
- ULPI write failures unwind clocks but do not restore previous ULPI register values.
- Fixed calibration values (`0xff`, `0xa8`) are hardware-specific constants.
- No reset/regulator handling is present, so board integration must supply stable power/reset externally.

## Test/Build Signals
- Build signal: compile with ULPI and pinctrl support.
- Probe signal: required clocks and pinctrl must be present.
- Runtime signal: power-on should program ULPI registers and select pins without error.
- USB signal: HSIC-connected device should enumerate and remain stable after power cycles.
