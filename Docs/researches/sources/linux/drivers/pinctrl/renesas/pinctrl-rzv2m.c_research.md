# Research: sources/linux/drivers/pinctrl/renesas/pinctrl-rzv2m.c

## Purpose
This file implements the Renesas RZ/V2M pin controller and GPIO driver. It handles muxing, pin configuration, GPIO line control, and static SoC pin metadata for the R9A09G011 pinctrl block.

## Important APIs/data structures
`struct rzv2m_pinctrl` stores pinctrl device/descriptor, generated pin descriptors, SoC data, MMIO base, device, GPIO chip/range, register spinlock, and the mutex used when adding dynamic groups and functions. `struct rzv2m_pinctrl_data` points to port pin names, packed port configs, dedicated pin configs, and pin counts. `struct rzv2m_dedicated_configs` names non-GPIO dedicated pins.

Packed config macros encode port pin count, port register index, capability bits, and dedicated-pin metadata. Capability bits describe bias, drive strength, slew, and drive-strength voltage groups. Operation tables are `rzv2m_pinctrl_pctlops`, `rzv2m_pinctrl_pmxops`, and `rzv2m_pinctrl_confops`; GPIO callbacks are installed directly into `gpio_chip`.

## Control flow
Probe allocates state, gets OF match data, maps the single MMIO resource, enables the clock with `devm_clk_get_enabled()`, initializes locks, stores drvdata, and calls `rzv2m_pinctrl_register()`. Registration builds descriptors for all port pins and dedicated pins, attaches packed config values as `drv_data`, registers and enables pinctrl, then registers a GPIO chip after validating `gpio-ranges`.

DT map parsing accepts either a `pinmux` array or `pins` strings. `pinmux` nodes are converted into a dynamically added group/function pair; per-pin PSEL values are stored as function data and consumed by `rzv2m_pinctrl_set_mux()`. Mux programming masks input/output, writes the PFSEL field with write-enable bits, and unmasks input/output. Pinconf get/set validates per-pin capability bits and controls pull, drive strength in microamps, and slew-rate registers. GPIO request selects function 0 for GPIO; direction uses OE/IE write-enable registers, and get/set use DI/DO.

## Dependencies
The driver depends on Linux pinctrl, pinmux, pinconf, GPIO, OF, clk, platform-resource, MMIO, spinlock, and mutex APIs. It includes `dt-bindings/pinctrl/rzv2m-pinctrl.h` and local pinctrl framework headers. It expects RZ/V2M-style write-enable register semantics where upper bits gate writes to lower data bits.

## Integration points
The OF match table binds `renesas,r9a09g011-pinctrl`. Pinctrl states come from DT `pinmux`, `pins`, and generic pinconf properties. GPIO consumers use the registered gpiochip with names from `rzv2m_gpio_names`; this file does not implement GPIO IRQ support. Dedicated pins extend the pinctrl namespace beyond the GPIO line range for pinconf-only control.

## Risks
The pinconf set path mutates the local `bit` variable when handling two-bit fields; multiple configs in one call for the same pin can depend on that mutation if a two-bit config precedes another operation. Packed port metadata must match the hardware register index and pin count or validation and register writes will be wrong. GPIO request does not call `rzv2m_validate_gpio_pin()`, so correctness relies on gpio-ranges and chip line count matching the SoC table. Write-enable register programming is hardware-specific and easy to invert, especially for slew rate where the code writes `!arg`.

## Test/build signals
Build success requires the RZ/V2M binding header and pinctrl/GPIO APIs. Runtime signals include probe logging `pinctrl-rzv2m support registered`, successful clock enablement and `gpio-ranges` validation, DT pinctrl states applying correct PFSEL values, pinconf readback for pull/drive/slew, and GPIO direction/value tests over valid port pins.
