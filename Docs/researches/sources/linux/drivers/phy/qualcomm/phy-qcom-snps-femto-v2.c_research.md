# Research: sources/linux/drivers/phy/qualcomm/phy-qcom-snps-femto-v2.c

## Purpose
This file implements the Qualcomm Synopsys FEMTO USB high-speed PHY v2 driver. It handles clocks, reset, regulators, UTMI/HS control programming, optional DT-driven tuning overrides for 7nm PHYs, and runtime PM suspend behavior.

## Important APIs/Data Structures
- `struct qcom_snps_hsphy` stores the device, generic PHY, MMIO base, clocks, reset, regulators, initialization state, USB mode, and a tuning update sequence.
- `struct override_param`, `struct override_param_map`, and `struct phy_override_seq` map DT physical tuning values to register masks and encoded register values.
- `sc7280_snps_7nm_phy` defines supported tuning properties such as HS disconnect, squelch, amplitude, pre-emphasis, rise/fall, crossover voltage, and impedance.
- PHY ops are `qcom_snps_hsphy_init`, `qcom_snps_hsphy_exit`, and `qcom_snps_hsphy_set_mode`.
- Runtime PM ops call `qcom_snps_hsphy_suspend` and `qcom_snps_hsphy_resume`.

## Control Flow
Probe maps MMIO, initializes required clocks (`ref`, optional `cfg_ahb`), gets the reset and regulators, enables runtime PM but forbids it by default, creates the generic PHY, stores driver data, reads optional tuning properties from match data, and registers an OF PHY provider.

Init enables regulators and clocks, asserts/deasserts reset, enables UTMI common overrides, sets POR/FSEL/refclk/VBUS controls, applies any precomputed tuning writes, bypasses the regulator, enables suspend controls, exits SIDDQ, clears POR and override bits, and marks the PHY initialized. Exit asserts reset, disables clocks/regulators, and clears the initialized flag. Runtime suspend only performs host-mode autoresume timing work if the PHY has been initialized.

## Dependencies
- Linux platform, PHY, runtime PM, clock, reset, regulator, MMIO, OF, and module APIs.
- Compatible strings include `qcom,sm8150-usb-hs-phy`, `qcom,usb-snps-hs-5nm-phy`, `qcom,usb-snps-hs-7nm-phy`, and `qcom,usb-snps-femto-v2-phy`.
- The 7nm compatible can attach `sc7280_snps_7nm_phy` match data for DT tuning parsing.

## Integration Points
- USB controllers consume the PHY through `of_phy_simple_xlate`.
- Runtime PM can be re-enabled by userspace through sysfs `power/control`.
- Host-mode wake behavior depends on the consumer calling `set_mode(PHY_MODE_USB_HOST, ...)`.
- DT properties provide electrical tuning without changing code tables.

## Risks
- Tuning lookup falls through to the last table entry when a DT value is not found exactly; invalid values may select an unintended encoding.
- Runtime resume is effectively a debug stub, so suspend behavior relies on hardware retaining programmed state.
- The optional `cfg_ahb` clock handling is custom because existing DTs may omit it.
- Initialization order uses many direct register writes with only readback barriers in the mask helper; wrong resets/clocks may cause silent writes to be lost.

## Test/Build Signals
- Build signal: compile with Qualcomm SNPS HS PHY support and all tuning tables.
- Probe signal: required `ref` clock, reset, and three regulators (`vdda-pll`, `vdda33`, `vdda18`) must resolve.
- Init signal: registers should be programmed and `phy_initialized` set without reset or clock errors.
- Runtime signal: host-mode suspend should toggle `USB2_AUTO_RESUME` and resume should leave the PHY usable.
