# Research: sources/linux/drivers/pinctrl/pinctrl-pef2256.c

## Purpose

`pinctrl-pef2256.c` implements a compact pinmux driver for the Lantiq/Infineon PEF2256 FALC56 framer. It exposes receive port pins `RPA` through `RPD` and transmit port pins `XPA` through `XPD` as one-pin groups, then programs the device's port configuration registers `PC1` through `PC4` to select framing, signaling, clock, GPIO, or other per-port functions.

The driver supports both PEF2256 version 1.2 and later 2.x variants. The two hardware versions use different bitfield layouts and the 2.x variant exposes extra GPIO/loss-of-signal functions.

## Important APIs/Data Structures

- `struct pef2256_pinreg_desc` records the register offset and bit mask associated with one exposed pin group.
- `struct pef2256_function_desc` records a function name, supported group list, group count, and pre-encoded bitfield value.
- `struct pef2256_pinctrl` is runtime state containing the device, parent regmap, hardware version, generated `pinctrl_desc`, and selected version-specific function table.
- `pef2256_v12_pins[]` and `pef2256_v2x_pins[]` describe the same eight logical pins but with version-specific receive/transmit masks.
- `pef2256_v12_functions[]` and `pef2256_v2x_functions[]` define the available mux functions and their encoded values.
- `pef2256_pctlops` exposes one pinctrl group per pin; `pef2256_pmxops` exposes function enumeration and mux setting.

## Control Flow

The platform probe allocates `struct pef2256_pinctrl`, points its firmware node at the parent device node, fetches the parent `struct pef2256`, and reads the parent regmap and hardware version through `pef2256_get_regmap()` and `pef2256_get_version()`.

Before registering pinctrl, `pef2256_reset_pinmux()` writes a non-reset mux pattern to all four `PC` registers. The comment explains why: hardware reset values select `SYPR`/`SYPX` on all RPx/XPx pins, but only one pin can validly be muxed to each of those signals. Version 1.2 is reset to `XCLK | RFSP`; 2.x is reset to `GPI` on both receive and transmit fields.

`pef2256_register_pinctrl()` fills the mutable `pctrl_desc` embedded in runtime state. It selects pin and function tables by hardware version, then calls `devm_pinctrl_register()`.

Pinctrl group callbacks simply return the pin count, pin name, and single pin number because each group is one pin. Function callbacks return rows from the selected function table. `pef2256_set_mux()` looks up the target pin's `pef2256_pinreg_desc`, reads the selected function's pre-encoded value, and calls `regmap_update_bits()` with the pin's mask. For 2.x combined GPIO functions, the function value contains both receive and transmit field encodings; the group-specific mask ensures only the relevant side is written.

## Dependencies

The driver depends on the Linux platform, module, OF, pinctrl, pinmux, generic pinconf device-tree mapping, regmap, and PEF2256 framer subsystems. Hardware access is delegated to the parent framer driver through `<linux/framer/pef2256.h>`.

There is no GPIO chip or pinconf implementation in this file despite including generic pinconf parsing in `pinctrl_ops`. The driver's active behavior is limited to mux selection.

## Integration Points

The platform driver is named `"lantiq-pef2256-pinctrl"` and is expected to be instantiated as a child of the PEF2256 framer device. It inherits the parent's firmware node with `device_set_node()`, allowing pinctrl states from the parent node to bind to this child device.

The pinctrl core consumes one group per pin and version-specific function lists. Device-tree pinctrl clients can request functions such as `SYPR`, `RFSP`, `SYPX`, `XCLK`, or on 2.x `GPI`, `GPOH`, `GPOL`, and `LOS` where supported.

## Risks

- The register reset step writes all four port configuration registers unconditionally during probe. Any bootloader-established pinmux state is replaced.
- Validity constraints such as "only one pin can be muxed to SYPR/SYPX" are not enforced after registration. Device-tree or runtime pinctrl requests can select duplicate exclusive functions.
- The driver assumes the parent device has valid driver data and exposes a regmap/version. A mismatched child device would fail poorly if parent setup is incomplete.
- The v1.2 `PEF2256_12_PC_XPC_MASK` is `GENMASK(4, 0)`, overlapping one bit beyond the four-bit 2.x transmit field. That appears intentional for the hardware version but makes cross-version table edits risky.

## Test/Build Signals

Build coverage requires the PEF2256 framer API and pinctrl support. Useful warnings would include compound literal lifetime misuse in pin descriptors, version enum changes, or regmap API changes.

Runtime tests should confirm that probe resets `PC1` through `PC4` to the intended version-specific values, that pinctrl lists eight groups, that version 1.2 lacks 2.x-only GPIO functions, and that each mux request updates only the masked bits for the selected RP or XP pin. Negative tests should verify unsupported function/group combinations are rejected by the pinctrl core or fail naturally before `set_mux()` is invoked.
