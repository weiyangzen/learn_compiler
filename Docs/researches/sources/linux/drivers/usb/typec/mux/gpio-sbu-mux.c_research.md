# Research: sources/linux/drivers/usb/typec/mux/gpio-sbu-mux.c

## Purpose
`gpio-sbu-mux.c` implements a generic GPIO-controlled SBU mux for Type-C designs. It controls one GPIO for SBU path enable and one GPIO for SBU lane selection/swapping.

## Important APIs/Data Structures
- `struct gpio_sbu_mux` stores optional enable GPIO, required select GPIO, registered Type-C switch/mux devices, mutex, and cached enabled/swapped state.
- `gpio_sbu_switch_set()` maps Type-C orientation to select GPIO and disables the path for no orientation.
- `gpio_sbu_mux_set()` enables SBU routing for DP modes C/D/E and disables for safe/USB modes.

## Control Flow
- Probe acquires GPIOs, registers a Type-C orientation switch and mode mux using the platform device fwnode, and stores driver data.
- Switch changes update cached state and only write GPIOs when values differ.
- Mux changes require an enable GPIO; without it, the mux callback returns `-EOPNOTSUPP`.
- Remove disables the SBU path and unregisters mux/switch devices.

## Dependencies
- Depends on platform driver core, GPIO descriptors, mutexes, Type-C mux APIs, and DP mode constants.
- Matches OF compatible `"gpio-sbu-mux"`.

## Integration Points
- Useful as a simple board-level component connected by fwnode graph to a Type-C controller.
- Provides both orientation-switch and mode-switch functionality through the Type-C mux class.

## Risks
- If no enable GPIO exists, orientation switching still works but mode-control requests cannot enable/disable SBU through this mux.
- GPIO polarity must be correctly described in firmware; the driver writes logical values directly.
- Unsupported modes are ignored rather than rejected, leaving prior enable state unchanged.

## Test/Build Signals
- Kconfig symbol is `TYPEC_MUX_GPIO_SBU`.
- Runtime signals include platform probe, GPIO value changes on orientation and DP/USB transitions, and clean disable on remove.
