# Research: sources/linux/drivers/phy/qualcomm/phy-qcom-usb-hs-28nm.c

## Purpose
This file implements a Qualcomm 28nm high-speed USB PHY driver for the Femto PHY. It controls initialization sequences, resets, clocks, regulators, retention state, and high-voltage DP/DM wake interrupt configuration.

## Important APIs/Data Structures
- `struct hsphy_priv` stores MMIO base, clock bulk array, PHY and POR resets, regulators, match init data, and current USB mode.
- `struct hsphy_init_seq` and `struct hsphy_data` describe compatible-specific register writes with optional microsecond delays.
- `enum hsphy_vreg` names supplies `vdd`, `vdda1p8`, and `vdda3p3`.
- PHY ops are `qcom_snps_hsphy_init`, `qcom_snps_hsphy_exit`, `qcom_snps_hsphy_power_on`, `qcom_snps_hsphy_power_off`, and `qcom_snps_hsphy_set_mode`.
- Helper functions manage HV interrupts, SIDDQ retention, core reset, POR reset, and init table replay.

## Control Flow
Probe maps MMIO, allocates and gets `ref`, `ahb`, and `sleep` clocks, obtains `phy` and `por` resets, gets regulator supplies, reads match data, creates the PHY, registers the provider, and sets regulator load constraints for 1.8V and 3.3V supplies.

`init` enables clocks, resets the PHY, applies optional init sequence data, and performs a POR reset while ensuring SIDDQ is cleared. `power_on` enables regulators, disables HV interrupts, and exits retention. `power_off` enters retention, enables wake interrupts based on `mode`, and disables regulators. `exit` disables clocks.

## Dependencies
- Linux platform, PHY, regulator, clock, reset, OF graph, and MMIO APIs.
- Compatible `qcom,usb-hs-28nm-femtophy` uses `hsphy_data_femtophy`.
- USB consumers must call `set_mode` with high/full/low-speed host/device modes for accurate DP/DM wake interrupt polarity.

## Integration Points
- Exposes a generic PHY through `of_phy_simple_xlate`.
- Coordinates with USB controller low-power operation by entering retention and enabling DP/DM wake interrupts on power-off.
- Match data supplies hard-coded Femto initialization writes.

## Risks
- Wake interrupt masks depend on the last `set_mode`; if no mode is set, it enables default no-device triggers.
- Regulator load values are set at probe but only the error path clears the 1.8V load after a 3.3V failure; remove-time load cleanup is absent.
- Init sequence values are raw register constants with limited validation.
- Power-on does not enable clocks; consumers must respect PHY framework ordering by calling init before power_on.

## Test/Build Signals
- Build signal: compile with Qualcomm 28nm HS PHY support.
- Probe signal: all three clocks, two resets, and three regulators must resolve.
- Init signal: reset and POR sequences should complete without errors.
- Runtime signal: power transitions should enter/exit SIDDQ retention and USB wake from DP/DM changes should work for HS/FS/LS modes.
