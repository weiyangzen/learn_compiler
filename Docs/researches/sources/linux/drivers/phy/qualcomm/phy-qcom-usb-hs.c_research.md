# Research: sources/linux/drivers/phy/qualcomm/phy-qcom-usb-hs.c

## Purpose
This file implements a Qualcomm ULPI high-speed USB PHY driver. It configures ULPI registers, clocks, regulators, optional POR reset, optional vendor init sequence, and optional extcon-based VBUS handling.

## Important APIs/Data Structures
- `struct ulpi_seq` stores vendor-specific ULPI init address/value pairs read from DT.
- `struct qcom_usb_hs_phy` stores the ULPI device, generic PHY, `ref` and `sleep` clocks, `v1p8` and `v3p3` regulators, optional reset, init sequence, optional VBUS extcon, and notifier block.
- PHY ops are `qcom_usb_hs_phy_power_on`, `qcom_usb_hs_phy_power_off`, and `qcom_usb_hs_phy_set_mode`.
- `qcom_usb_hs_phy_vbus_notifier()` updates ULPI VBUS valid state when extcon changes.

## Control Flow
Probe allocates state, reads `qcom,init-seq` as address/value pairs, gets clocks/regulators, obtains optional `por` reset, creates the PHY, looks up optional VBUS extcon by phandle, initializes the notifier, and registers a PHY provider.

Power-on enables clocks, sets regulator load/voltage and enables regulators, writes vendor init sequence entries, optionally resets the PHY, and registers the VBUS notifier after applying initial extcon state. Power-off unregisters the notifier if present, disables regulators, and disables clocks. `set_mode` either configures ULPI interrupt enable registers when extcon is absent or selects internal/external VBUS handling when extcon is present.

## Dependencies
- Linux ULPI bus/driver, ULPI register definitions, PHY, clock, regulator, reset, extcon, notifier, and OF APIs.
- Device-tree compatible: `qcom,usb-hs-phy`.
- Optional `qcom,init-seq` property and optional extcon phandle.

## Integration Points
- Registered as a ULPI driver, not a platform driver.
- USB controller consumes the generic PHY through `of_phy_simple_xlate`.
- Extcon integration lets an external VBUS detector drive `ULPI_MISC_A_VBUSVLDEXT`.
- Mode changes from USB core update ULPI session/ID or VBUS behavior.

## Risks
- `qcom,init-seq` length is not explicitly required to be even; odd lengths would partially populate `struct ulpi_seq`.
- VBUS notifier registration happens on every power-on and unregister on power-off; repeated or failed transitions need balanced handling.
- Non-defer reset lookup failures are treated as absence, which may hide DT mistakes.
- Regulator load/voltage errors unwind partially; hardware may require settling delays not present here.

## Test/Build Signals
- Build signal: compile with ULPI and extcon support combinations.
- Probe signal: `ref`, `sleep`, `v1p8`, and `v3p3` must resolve; reset and extcon are optional as coded.
- Runtime signal: ULPI writes should succeed during init sequence and mode changes.
- USB signal: host/device/OTG modes should set correct interrupts or VBUS override state and allow enumeration.
