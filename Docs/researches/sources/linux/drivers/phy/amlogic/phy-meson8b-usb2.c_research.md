# Research: sources/linux/drivers/phy/amlogic/phy-meson8b-usb2.c

## Purpose
This driver controls USB2 PHYs on Meson8, Meson8b, Meson8m2, and GXBB. It configures clocks, reset, UTMI reference selection, host/device behavior, and optional ACA-based ID detection for host mode.

## Important APIs/Data Structures
`struct phy_meson8b_usb2_match_data` carries the `host_enable_aca` quirk. `struct phy_meson8b_usb2_priv` stores regmap, USB dual-role mode, two clocks, optional reset, and match data. The PHY ops implement only `.power_on` and `.power_off`; register definitions cover config, control, ADP/BC, debug UART, test, and tune registers.

## Control Flow
Probe maps MMIO, loads match data, initializes the regmap, gets `usb_general` and `usb` clocks, gets optional shared reset, reads the controller dual-role mode via `of_usb_get_dr_mode_by_phy()`, creates the PHY, and registers a simple provider. Power-on resets the hardware, enables both clocks, selects 32 kHz alternate clock and reference/FSEL values, toggles power-on reset, enables SOF toggle output, and if host mode clears IDDQ. For SoCs requiring ACA, it enables ACA and checks `ACA_PIN_FLOAT`, returning an error if ID detection failed. Power-off sets IDDQ in host mode, disables clocks, rearms reset, and asserts power-on reset.

## Dependencies
The driver depends on generic PHY, regmap MMIO, clocks, optional reset controls, OF USB helpers, and per-compatible match data.

## Integration Points
Compatible strings include `amlogic,meson8-usb2-phy`, `amlogic,meson8b-usb2-phy`, `amlogic,meson8m2-usb2-phy`, and `amlogic,meson-gxbb-usb2-phy`. It integrates with USB controller DT dual-role configuration.

## Risks
Missing dual-role configuration is fatal. ACA failure disables clocks and returns `-EINVAL`, which can prevent host operation on boards with incorrect ID wiring. There is no explicit `.init`, so all sequencing is in power-on/off.

## Test/Build Signals
Runtime signals are successful clock/reset operations, correct host/device mode from DT, USB enumeration, and absence of the `USB ID detect failed!` warning on host boards.
