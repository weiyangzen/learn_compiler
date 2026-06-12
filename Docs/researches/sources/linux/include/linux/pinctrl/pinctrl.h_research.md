# Research: sources/linux/include/linux/pinctrl/pinctrl.h

## Purpose
Declares the main pinctrl provider-facing interface: pin descriptors, pin groups, GPIO ranges, controller operation tables, registration APIs, and function descriptors.

## Important APIs/Data Structures
`struct pinctrl_pin_desc` describes pins; `struct pingroup` and `PINCTRL_PINGROUP()` describe groups; `struct pinctrl_gpio_range` maps GPIO number ranges to controller pins. `struct pinctrl_ops` supplies group enumeration and DT map parsing. `struct pinctrl_desc` registers pins plus `pctlops`, `pmxops`, and `confops`. `struct pinfunction` and helper macros describe selectable functions, including GPIO-flagged functions.

## Control Flow
Drivers populate a `pinctrl_desc`, call register/init helpers, then enable the controller. The core later queries groups, parses DT maps, attaches GPIO ranges, resolves functions, and fetches driver data through accessor APIs.

## Dependencies
Includes `linux/bits.h` and `linux/types.h`; uses forward declarations for device, OF node, GPIO chip, module, seq file, pinctrl map, pinmux, and pinconf types.

## Integration Points
This is the integration hub between pinctrl core, pinmux, pinconf, GPIO ranges, Device Tree parsing, module lifetime, debugfs, and optional consumer device links.

## Risks
Registration sequencing is important: newer APIs split register/init and enable, while older helpers are documented as discouraged. Incorrect GPIO range mapping can break GPIO-to-pin ownership and mux conflict checks.

## Test/Build Signals
Provider drivers should compile with combinations of `CONFIG_OF`, `CONFIG_PINCTRL`, and `CONFIG_GENERIC_PINCONF`. Runtime signals include successful controller registration, DT map parsing, GPIO range lookup, and pin group queries.
