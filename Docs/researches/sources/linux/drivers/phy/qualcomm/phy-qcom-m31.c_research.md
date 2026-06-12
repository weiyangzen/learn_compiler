# Research: sources/linux/drivers/phy/qualcomm/phy-qcom-m31.c

## Purpose

This file implements the Qualcomm M31 USB2 high-speed PHY driver for IPQ-family SoCs. It exposes a generic PHY provider and applies compatible-specific register programming for UTMI/HS PHY bring-up, including IPQ5018 and IPQ5332 tuning sequences.

## Important APIs/Data Structures

- `struct m31_phy_regs` is a simple register sequence entry with offset, value, and optional microsecond delay.
- `struct m31_priv_data` carries compatible-specific sequence data and an `ulpi_mode` flag.
- `struct m31usb_phy` stores the generic PHY, MMIO base, selected register table, regulator, clock, reset, and ULPI mode state.
- `m31usb_phy_gen_ops` maps `.power_on` to `m31usb_phy_init()` and `.power_off` to `m31usb_phy_shutdown()`.
- `m31usb_phy_id_table` maps `qcom,ipq5018-usb-hsphy` and `qcom,ipq5332-usb-hsphy` to their sequences.

## Control Flow

- Probe maps resource 0, gets reset index 0, gets the unnamed clock, reads match data, creates the PHY, obtains the `vdd` regulator, stores driver data, and registers an OF PHY provider.
- Power-on enables `vdd`, enables the configuration/reference clock, pulses reset, optionally clears `USB2PHY_PORT_UTMI_CTRL2` for ULPI mode, writes `POWER_UP`, and walks the selected register sequence.
- Power-off writes `POWER_DOWN`, disables the clock, and disables `vdd`.
- Register delays are per-entry, so the table controls both programming order and timing.

## Dependencies

- Kernel PHY framework, platform resources, reset framework, clock framework, regulator framework, delay helpers, and MMIO accessors.
- Device tree compatible data is mandatory because probe dereferences the returned match data to select the register table.

## Integration Points

- USB controller nodes consume this PHY via the generic OF PHY provider.
- Power sequencing integrates with board supplies through the `vdd` regulator and with SoC clocks through the unnamed clock.
- The IPQ5332 table adds extra XCFGI transmit/current/tuning writes beyond the IPQ5018 sequence.

## Risks

- Probe assumes `of_device_get_match_data()` succeeds and does not explicitly guard against a NULL `data` pointer.
- Register programming uses full `writel()` values rather than masked updates, so table entries must be correct for the whole register.
- Reset is pulsed without checking assert/deassert return values.
- `ulpi_mode` support is present but no listed compatible enables it; future users need to verify the control register write is sufficient.

## Test/Build Signals

- Build signal is successful registration of `m31usb_phy_driver` through `module_platform_driver()`.
- Probe testing should verify resource acquisition for MMIO, reset, clock, `vdd`, PHY creation, and provider registration.
- Runtime signal is successful USB2 PHY power-on/off by a USB controller on IPQ5018 or IPQ5332.
- Oscilloscope or USB compliance testing is relevant for the IPQ5332 transmit tuning values because the driver has no self-test for signal quality.
