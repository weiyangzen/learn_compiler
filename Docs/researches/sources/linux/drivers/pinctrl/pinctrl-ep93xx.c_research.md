# Research: sources/linux/drivers/pinctrl/pinctrl-ep93xx.c

## Purpose
This is a group-only pin controller for Cirrus EP93xx SoCs. It selects predefined pin groups by updating the EP93xx system controller `DeviceCfg` register through an auxiliary regmap device, with variant-specific pin and group tables for EP9301/9302, EP9307, and EP9312/9315 families.

## Important APIs/Data Structures
- `enum ep93xx_pinctrl_model` distinguishes the supported SoC table sets.
- `struct ep93xx_pmx` stores device, pinctrl device, auxiliary regmap device, regmap, and selected model.
- `struct ep93xx_pin_group` wraps a `struct pingroup` with DeviceCfg mask/value fields.
- `PMX_GROUP()` builds static group descriptors.
- `ep93xx_pmx_functions` exposes high-level functions: `spi`, `ac97`, `i2s`, `pwm`, `keypad`, `pata`, `lcd`, and `gpio`.

## Control Flow
`ep93xx_pmx_probe()` receives an auxiliary device, obtains the shared regmap and update callback, selects the correct pin table and pin count based on `driver_data`, points the pinctrl device at the parent firmware node, and registers pinctrl. Group callbacks choose the correct variant-specific group table. `ep93xx_pmx_set_mux()` selects the group, reads DeviceCfg, updates only the group's mask bits via the auxiliary locked update helper, rereads DeviceCfg, computes the expected value, and reports a hardware-limitation error if requested bits did not change as expected.

## Dependencies
- Auxiliary bus, EP93xx SoC support (`linux/soc/cirrus/ep93xx.h`), regmap, shared syscon-like register access, pinctrl, pinmux, generic DT mapping, and `pinctrl-utils`.
- Auxiliary IDs: `soc_ep93xx.pinctrl-ep9301`, `soc_ep93xx.pinctrl-ep9307`, `soc_ep93xx.pinctrl-ep9312`.

## Integration Points
- Registers as an `auxiliary_driver`, so it is created by EP93xx SoC core code rather than matching a direct platform node.
- Uses the parent firmware node so OF pinctrl lookup can find this child pinctrl device.
- Shares and locks DeviceCfg access through `ep93xx_regmap_adev::update_bits`.

## Risks
- The static global `ep93xx_pmx_desc` is mutated during probe for the selected variant; concurrent multi-instance use would be unsafe, though the hardware is SoC-global.
- Hardware may refuse some DeviceCfg changes; the driver detects mismatches and returns `-EINVAL`.
- This is group-only and has no pinconf or GPIO chip support.
- Function-to-group lists are static and not filtered by model, so invalid combinations rely on group selector availability and DT correctness.

## Test/Build Signals
- Build requires auxiliary bus, EP93xx SoC support, regmap, and pinctrl.
- Runtime validation should cover all auxiliary IDs, correct variant detection, pinctrl registration against the parent node, representative DeviceCfg mux changes, failure reporting for unchanged protected bits, and DT mapping for group-only nodes.
