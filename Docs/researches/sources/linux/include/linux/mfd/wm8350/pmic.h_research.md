# Research: sources/linux/include/linux/mfd/wm8350/pmic.h

## Purpose
This header defines the WM8350 PMIC/regulator register map and the public control interface for regulators, current sinks, LEDs, DCDC/LDO sequencing, and ISINK flash behavior. It complements the core header with rail-specific definitions and platform-facing registration helpers.

## Important APIs/Data Structures
Rail IDs are defined for DCDC1-DCDC6, LDO1-LDO4, and ISINK A/B, with `NUM_WM8350_REGULATORS` set to 12. Register macros cover current-sink drivers and flash control, requested/active/sleep rail state, power-check comparator, DCDC control/timeouts/low-power registers, limit switch control, LDO control/timeouts/low-power registers, fault masks, bandgap/oscillator trim control, and force-PWM registers.

`struct wm8350_led_platform_data` names LED policy and maximum current. `struct wm8350_led` stores LED class state, work item, brightness lock/value, regulator consumers/init data for the ISINK and backing DCDC, and enable/current state. `struct wm8350_pmic` tracks available DCDC/ISINK counts, ISINK-to-DCDC mapping, hibernate modes, regulator platform devices, and two LEDs.

Public functions register regulators/LEDs and configure DCDC slots, DCDC2/5 modes, LDO slots, and ISINK flash.

## Control Flow
The implied flow is: PMIC setup registers each rail with regulator init data, optional LED setup binds an ISINK and DCDC, and board or child code applies slot/mode/flash settings not represented by the standard regulator API. Runtime regulator operations update requested-state, voltage selector, timeout, sleep, and fault-action fields.

## Dependencies
It includes platform-device, LED, and regulator-machine headers. It forward-declares `struct wm8350`, `struct platform_device`, and `struct regulator_init_data`, while using regulator and LED framework types directly.

## Integration Points
This file integrates with the Linux regulator framework, LED class, WM8350 IRQ namespace, core register access, power sequencing, suspend/hibernate policy, and current-sink based LEDs or flash outputs.

## Risks
Rail IDs are shared with regulator registration arrays and must remain stable. DCDC2 and DCDC5 have boost/switch feedback controls that differ from voltage-selector DCDCs. Hibernate and slot fields are pre-shifted constants in some cases and raw masks in others, so caller-side composition must be careful.

## Test/Build Signals
Build signals include regulator and LED drivers compiling with these structures. Runtime signals include all expected regulators registering, voltage/mode changes applying, fault IRQs matching UV/OC events, LED current sinks operating with configured backing DCDC rails, and suspend/hibernate rail images matching platform policy.
