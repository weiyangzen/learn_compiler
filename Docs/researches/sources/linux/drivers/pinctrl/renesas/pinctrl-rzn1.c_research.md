# Research: sources/linux/drivers/pinctrl/renesas/pinctrl-rzn1.c

## Purpose
This file implements the Renesas RZ/N1 pinctrl driver. It models the SoC's two-level pinmux hardware, plus a third logical MDIO mux layer, and provides pinmux and generic pinconf support for 170 PL_GPIO pins.

## Important APIs/data structures
`struct rzn1_pinctrl_regs` mirrors the level 1 and level 2 mux register blocks, including the `status_protect` lock register and level-2 MDIO mux registers. `struct rzn1_pinctrl` stores device state, clock, pinctrl device, level 1/2 register bases, physical lock-register addresses, MDIO selections, and dynamically parsed functions/groups. `struct rzn1_pin_group` stores group name, function name, pins, and per-pin function IDs parsed from DT. `struct rzn1_pmx_func` links function names to groups.

The static `rzn1_pins[]` array declares pins `pl_gpio0` through `pl_gpio169`. Operation tables are `rzn1_pctrl_ops`, `rzn1_pmx_ops`, and `rzn1_pinconf_ops`. Key hardware helpers are `rzn1_hw_set_lock()`, `rzn1_pinctrl_mdio_select()`, and `rzn1_set_hw_pin_func()`.

## Control flow
Probe allocates the controller, initializes MDIO state to unset, maps level 1 and level 2 resources, records physical lock-register addresses, enables the clock, parses devicetree functions/groups, registers and enables pinctrl, and disables the clock on remove.

Devicetree parsing treats each top-level child as a function. A function may carry its own `pinmux` property and may also contain child groups. `rzn1_pinctrl_parse_groups()` decodes each `pinmux` cell into a pin number in the low byte and a mux function ID in bits 8..14. `rzn1_dt_node_to_map()` then maps function/group nodes to pinctrl mux maps and optional generic pinconf maps.

Mux application unlocks both mux levels, calls `rzn1_set_hw_pin_func()` for each group pin, then re-locks. That helper translates compound function IDs into level 1, level 2, and MDIO mux writes. Pinconf get/set reads or updates level-1 pull and drive fields, supports high-impedance by selecting the high-Z mux state, and applies group config by iterating over member pins.

## Dependencies
The driver depends on RZ/N1 devicetree binding constants from `dt-bindings/pinctrl/rzn1-pinctrl.h`, the Linux pinctrl/pinmux/pinconf framework, OF parsing, platform resources, clocks, MMIO access, and devm allocation helpers. Its DT binding expects `pinmux` properties carrying packed pin/function values and generic pinconf properties.

## Integration points
The OF match table binds `renesas,rzn1-pinctrl`. Pinctrl consumers select DT-defined functions and groups rather than a static group table in C. Pinconf consumers can request bias pull-up, pull-down, disable, drive strength, and high-impedance. The driver does not register a gpiochip in this file; it focuses on pinmux/pinconf for PL_GPIO pins.

## Risks
The compound function numbering spans level 1, level 2, and MDIO selections, so off-by-one or binding mismatches can program the wrong mux level. MDIO selection is global per MDIO channel; conflicting groups only emit a warning and the later write wins. The file notes that hardware writes are assumed serialized, so adding concurrent call paths would need explicit locking analysis. DT parsing allocates functions/groups dynamically, making malformed child structure or packed values a primary failure mode.

## Test/build signals
Build success requires the RZ/N1 binding header and pinctrl utility APIs. Runtime signals include probe logging `probed`, successful mapping of both register resources, clock enablement, parsed functions/groups from DT, pinctrl state changes writing level 1/2 registers, and pinconf reads returning expected pull/drive/high-Z state.
