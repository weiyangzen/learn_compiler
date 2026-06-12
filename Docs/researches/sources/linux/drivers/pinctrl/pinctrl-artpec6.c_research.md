# Research: sources/linux/drivers/pinctrl/pinctrl-artpec6.c

## Purpose

`pinctrl-artpec6.c` implements the Axis ARTPEC-6 pin controller. It provides static pin/group/function tables, mux selection through per-pin registers, generic pinconf support for bias and drive strength, and early platform-driver registration.

## Important APIs and Data Structures

- `struct artpec6_pmx` holds device, pinctrl device, MMIO base, and table pointers.
- `artpec6_pins[]` enumerates 97 pins covering GPIO, UART, NAND, SDIO, and Ethernet signals.
- `artpec6_pin_groups[]` maps functional groups to pin arrays and a mux configuration value.
- `pin_register[]` maps pin ranges to register regions with holes in the MMIO layout.
- `artpec6_pmx_functions[]` maps function names to supported groups.
- `artpec6_pmx_ops` implements function/group enumeration, `set_mux`, and GPIO request muxing.
- `artpec6_pconf_ops` is marked generic and supports per-pin and group config for bias and drive strength.

## Control Flow

Probe maps the resource, calls `artpec6_pmx_reset()` to set all pins to default 8 mA drive strength, initializes table pointers, registers the pinctrl descriptor, and stores driver data. Device-tree maps are created by `pinconf_generic_dt_node_to_map_all()`.

Muxing calls `artpec6_pmx_select_func()`, which iterates each pin in a group, skips pins above `ARTPEC6_MAX_MUXABLE`, computes the register offset through `artpec6_pmx_reg_offset()`, clears the SEL field, and writes either GPIO config 0 or the group's function config. Pinconf get/set reads the same per-pin register and manipulates UDC bias bits or drive-strength bits. Group config applies the per-pin setter across the group.

## Dependencies

The driver depends on platform resources, OF matching, MMIO accessors, pinctrl core, generic pinconf parsing/debug support, and `pinctrl-utils.h`.

## Integration Points

It binds `axis,artpec6-pinctrl` and registers through `arch_initcall()`. It integrates with DT generic pinconf mappings, pinmux state selection for ARTPEC-6 peripherals, and GPIO ownership through `gpio_request_enable` for pins 0-31.

## Risks

- `uart4grps[]` references `uart4grp1`, but the visible group table only defines `uart4grp0`; selecting that missing group name would fail lookup in core paths.
- `artpec6_pconf_get()` checks `pin >= pmx->num_pins` and then logs `pmx->pins[pin].name`, which would be out of bounds in the error path.
- Register access has no explicit locking, so concurrent mux/config changes rely on higher-level pinctrl serialization.
- Pins above `ARTPEC6_MAX_MUXABLE` silently skip SEL programming.

## Test/Build Signals

Signals include successful `arch_initcall()` driver registration, probe for `axis,artpec6-pinctrl`, DT pinctrl state application for listed groups, readable generic pinconf debug output, and correct drive-strength/bias register values after state selection.
