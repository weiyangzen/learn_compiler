# Research: sources/linux/drivers/pinctrl/pinctrl-th1520.c

## Purpose

`pinctrl-th1520.c` is the pinctrl and pinconf driver for the T-Head TH1520 SoC. It supports three pad groups selected by Device Tree, exposes every pad as a one-pin group, dynamically creates pinmux functions from DT pinctrl states, programs mux selectors and pad configuration registers, and provides GPIO mux/direction integration.

## Important APIs and Data Structures

- `struct th1520_pad_group` bundles a pad-group name, pin descriptor array, and pin count.
- `struct th1520_pinctrl` stores the pinctrl descriptor, mutex for dynamic function creation, raw spinlock for register access, MMIO base, and pinctrl device.
- `TH1520_PAD()` encodes a pin's supported mux types and flags into `drv_data`.
- `th1520_group1_pins`, `th1520_group2_pins`, and `th1520_group3_pins` define the SoC's pad groups.
- Mux type strings map DT `function` names such as `gpio`, `uart`, `i2c`, `gmac0`, and `jtag` to `enum th1520_muxtype`.
- `th1520_pinctrl_ops`, `th1520_pinmux_ops`, and `th1520_pinconf_ops` register one-pin groups, dynamic DT maps, mux setting, GPIO hooks, and generic pin configuration.

## Control Flow

Probe maps the MMIO resource, enables the controller clock, reads `thead,pad-group`, selects one of the three static pad groups, fills the pinctrl descriptor, initializes locks, registers and initializes pinctrl, and enables it.

Groups are one-to-one with pins. Group count, name, and pins come directly from the selected descriptor's pin array. Debug output can display raw mux or pad config register values when debugfs is enabled.

DT map creation walks available children of a pinctrl state node. Each child must list `pins`; it may also provide generic pinconf properties and a `function`. The parser creates pin config maps for each listed pin, creates mux maps for each listed pin when a function is present, and dynamically adds a generic pinmux function named from the DT state/child path with the mux type stored in `function_desc.data`.

Pinconf uses 16-bit fields, two pins per 32-bit pad config register. Supported generic configs include bias disable, pull-down, pull-up with normal or strong pull strength, drive strength, input enable, Schmitt trigger, and slew rate. Set operations batch mask/value changes and perform a locked read-modify-write.

Pinmux uses 4-bit fields, eight pins per mux register starting at offset `0x400`. `th1520_pinmux_set()` searches the pin's encoded muxdata for the requested mux type and writes the selector index if supported. GPIO request forces the GPIO mux type, and GPIO direction updates the input-enable pad bit.

## Dependencies

- Platform MMIO and clock framework.
- Pinctrl generic function/group APIs, generic DT pinconf parser, pinmux helpers, and pinconf generic packing.
- Device Tree properties `thead,pad-group`, child `pins`, and optional child `function`.
- Raw spinlocks for register read-modify-write serialization.

## Integration Points

- Compatible string is `thead,th1520-pinctrl`.
- Multiple controller instances can represent different pad groups through `thead,pad-group`.
- Pinctrl consumers list literal pin names and optional function strings in DT; the driver creates function entries at map-parse time.
- GPIO consumers integrate through pinmux callbacks: GPIO request selects the GPIO mux, and gpio direction controls the pad input-enable bit.
- Pad descriptors carry per-pin mux availability, so invalid function/pin combinations are rejected at mux set time.

## Risks

- Dynamic function creation happens during DT map parsing and is serialized by a mutex; repeated state parsing may add duplicate function names unless the pinctrl core rejects or tolerates them.
- Pins flagged `TH1520_PAD_NO_PADCFG` reject pinconf and GPIO direction padcfg changes may fail if called on such pads.
- `th1520_drive_strength_from_ma()` iterates with `ds < TH1520_PADCFG_DS`, where `TH1520_PADCFG_DS` is a bitmask value, not the array length; this works only because the mask value is 15 and deserves care if constants change.
- DT function strings must match the internal table exactly, and each selected pin must support the requested mux type.
- The register layout calculations rely on pin numbers intentionally containing gaps, as noted for group 1.

## Test and Build Signals

- Build signals include clock, platform MMIO, pinctrl generic maps, generic pinconf parser, and raw spinlock APIs.
- DT tests should instantiate all three pad groups, unknown pad-group values, unknown pin names, unknown functions, and pins without pad config.
- Functional tests should verify mux selection for representative peripherals, GPIO request/direction, all supported pinconf parameters, pull-up strength readback, and lock-protected RMW behavior under concurrent pinctrl requests.
- Debugfs output can help validate raw mux and pad config register contents.
