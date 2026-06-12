# Research: sources/linux/include/linux/mfd/wm8400-private.h

## Purpose

`wm8400-private.h` defines the internal WM8400 MFD core contract. It supplies the core device structure, the register count, the register address map, and non-audio field definitions for GPIO, regulators, power management, interrupts, shutdown status, and line comparator controls.

## Important APIs/Data Structures

- `WM8400_REGISTER_COUNT` declares `0x55` addressable registers.
- `struct wm8400` stores the parent `struct device *dev`, the shared `struct regmap *regmap`, and six regulator platform devices in `regulators[6]`.
- Register address macros cover ID/reset, power-management/audio/clocking registers, GPIO control, volume/mixer registers, LDO and DCDC controls, interface and PM registers, interrupt status/mask/levels, shutdown reason, and line circuits.
- GPIO field macros describe status, selection, debounce, IRQ enable, pull-up, pull-down, polarity, and GPI7/GPI8 enable behavior.
- Regulator and PM-related field macros cover LDO/DCDC enables, active discharge, voltage selectors, sleep behavior, undervoltage events, shutdown reason bits, and line comparator thresholds.
- Interrupt field macros define both status bits and interrupt mask bits for microphone detect, jack detect, codec sequence, thermal, line comparator, undervoltage, and regulator under-voltage conditions.

## Control Flow

The header has no functions. The implied runtime flow is that the WM8400 core initializes `struct wm8400`, creates regulator platform devices, and uses the register address and bit-field macros with regmap operations. Interrupt and regulator code read status/level registers, apply mask fields, and update LDO/DCDC control registers.

## Dependencies

- Includes `<linux/mfd/wm8400.h>` for the public platform interface and regulator IDs.
- Includes `<linux/mutex.h>`, `<linux/platform_device.h>`, and `<linux/regmap.h>`.
- Depends on the Linux device model via `struct device`.
- Depends on regmap for register I/O; this header does not provide direct read/write wrappers.

## Integration Points

- The WM8400 MFD core owns `struct wm8400` and shares the `regmap` with child functions.
- Regulator child devices are represented by the fixed six-element `regulators` array, matching the public IDs for four LDOs and two DCDCs.
- Regulator code uses the LDO/DCDC register macros and field masks to implement voltage and enable operations.
- Interrupt handling uses `WM8400_INTERRUPT_STATUS_1`, `_MASK`, and `WM8400_INTERRUPT_LEVELS` with the corresponding event and mask bits.
- Audio code can pair this file's register addresses with audio field definitions from `wm8400-audio.h`.

## Risks

- `regulators[6]` must stay aligned with the public regulator IDs; changing either side breaks child-device registration.
- The register address table includes sparse gaps, so iterating blindly from zero to `WM8400_REGISTER_COUNT` may touch reserved or absent addresses unless the regmap layer handles them.
- Interrupt status, mask, and level bits have similar names; mixing `*_EINT`, `IM_*`, and `*_LVL` fields can invert behavior.
- This is a private header: exposing it to board code would couple board configuration to internal register details.

## Test/Build Signals

- Build coverage comes from compiling WM8400 core and regulator users that include this private header.
- Regmap tests or probe-time checks should verify `WM8400_REGISTER_COUNT` and all register addresses match the regmap configuration.
- Runtime validation should cover regulator registration for all six supplies, interrupt mask/status handling, shutdown-reason readback, and line comparator threshold programming.
