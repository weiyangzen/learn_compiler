# Research: sources/linux/include/linux/mfd/wm8350/supply.h

## Purpose

`supply.h` defines the WM8350 PMIC battery charger and supply-facing interface used by the power-supply driver side of the MFD. It is a contract header: it names charger/supply register addresses, bit masks, interrupt indexes, charger policy values, and the small data structures that carry charger policy and registered `power_supply` devices.

## Important APIs/Data Structures

- Charger control registers are `WM8350_BATTERY_CHARGER_CONTROL_1` through `_3` at `0xA8` to `0xAA`.
- Charger status and configuration bits include `WM8350_CHG_ENA_R168`, `WM8350_CHG_ACTIVE`, `WM8350_CHG_PAUSE`, `WM8350_CHG_STS_MASK`, `WM8350_CHG_STS_OFF`, `WM8350_CHG_STS_TRICKLE`, `WM8350_CHG_STS_FAST`, voltage/current masks, timeout masks, and thermal/NTC monitor enables.
- Policy helper macros encode common board policy values: `WM8350_CHG_TRICKLE_50mA`, `WM8350_CHG_TRICKLE_100mA`, `WM8350_CHG_4_05V` through `WM8350_CHG_4_20V`, `WM8350_CHG_FAST_LIMIT_mA(x)`, `WM8350_CHG_EOC_mA(x)`, and trickle-start voltage selectors.
- Supply readback registers are `WM8350_USB_VOLTAGE_READBACK`, `WM8350_LINE_VOLTAGE_READBACK`, and `WM8350_BATT_VOLTAGE_READBACK`.
- Interrupt indexes cover charger temperature/failure/progress conditions plus USB, wall, and battery feedback events.
- `struct wm8350_charger_policy` stores machine-supplied charging limits and timing in mA, mV, and minutes.
- `struct wm8350_power` binds a platform device, battery/USB/AC `struct power_supply` objects, the active policy, and a `rev_g_coeff` calibration value.

## Control Flow

This header has no executable control flow. Runtime flow is implied by the constants: a power-supply driver reads supply voltage registers, configures the three charger-control registers from `struct wm8350_charger_policy`, decodes `WM8350_CHG_STS_MASK`, and reacts to the declared interrupt indexes for hot/cold/fail/timeout/start/end/ready/feedback events.

## Dependencies

- Includes `<linux/mutex.h>`, although this file does not declare a mutex-bearing structure itself.
- Includes `<linux/power_supply.h>` for `struct power_supply`.
- Uses `struct platform_device` by pointer without including `<linux/platform_device.h>` in this header.
- Depends on WM8350 core code to map the interrupt indexes and perform register I/O; this file only supplies symbolic register and bit definitions.

## Integration Points

- Machine or board setup code fills `struct wm8350_charger_policy`.
- The WM8350 power-supply implementation owns `struct wm8350_power` and registers `battery`, `usb`, and `ac` supplies with the kernel power-supply class.
- Charger interrupt handlers use the `WM8350_IRQ_CHG_*` and feedback IRQ indexes to update supply state and report events.
- Register programming uses the symbolic bit masks here with the core WM8350 register access layer.

## Risks

- `WM8350_CHG_FAST_LIMIT_mA(x)` and `WM8350_CHG_EOC_mA(x)` perform direct arithmetic and masking; invalid units or out-of-range policy values can silently wrap into hardware bitfields.
- Register fields are 16-bit masks, so callers must preserve unrelated bits when updating shared charger-control registers.
- USB and wall-current policies are represented separately; mixing the USB and non-USB limits can over-constrain or overdraw from a supply.
- The interrupt constants are numeric indexes, not Linux IRQ numbers; callers must route them through the WM8350 MFD IRQ mapping.

## Test/Build Signals

- Header self-consistency is mainly checked by compiling WM8350 power-supply users that include it.
- Useful build coverage comes from enabling the WM8350 MFD and power-supply driver paths that allocate `struct wm8350_power`, fill `struct wm8350_charger_policy`, and reference all charger/supply register constants.
- Runtime validation requires hardware or emulation that can exercise charger register programming, voltage readbacks, and charger/feedback IRQ delivery.
