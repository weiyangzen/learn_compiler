# Research: sources/linux/drivers/pinctrl/nxp/pinctrl-s32cc.c

## Purpose

This file implements the common NXP S32 Common Chassis pinctrl core. It is not a complete SoC driver by itself; it consumes SoC data supplied through `struct s32_pinctrl_soc_data` and implements the shared pinctrl, pinmux, pinconf, GPIO mux handoff, MMIO regmap translation, device-tree parsing, and optional suspend/resume behavior.

The common hardware model is based on MSCR/IMCR-style 32-bit registers. Pin IDs can be sparse and spread across multiple platform MMIO resources, so the core maps each pin ID through SoC-provided `s32_pin_range` entries before reading or writing registers.

## Important APIs/Data Structures

`struct s32_pinctrl` is the runtime driver state. It stores the device, registered pinctrl device, mapped memory regions, parsed SoC info, saved GPIO mux configurations, and a spinlock for the GPIO config list. Under `CONFIG_PM_SLEEP`, it also stores an array of saved pad register values.

`struct s32_pinctrl_mem_region` ties a regmap to a pin range and a short regmap name. `s32_get_region()`, `s32_regmap_read()`, `s32_regmap_write()`, and `s32_regmap_update()` translate pin IDs to per-region register offsets.

Device-tree parsing produces `struct s32_pinctrl_soc_info` content: functions, groups, and per-pin SSS values. A `pinmux` cell is decoded by `get_pin_no()` and `get_pin_func()`, where bits above `S32_PIN_ID_SHIFT` hold the pin ID and the low four bits hold the function.

The file registers `s32_pctrl_ops`, `s32_pmx_ops`, and `s32_pinconf_ops`. It supports generic configs for persistence, open drain, push pull, output enable, input enable, slew rate, pull disable/up/down, and high impedance.

## Control Flow

`s32_pinctrl_probe()` validates SoC data, allocates runtime state and a `pinctrl_desc`, initializes the GPIO config list, calls `s32_pinctrl_probe_dt()`, registers the pinctrl device, and allocates suspend context if sleep PM is enabled.

`s32_pinctrl_probe_dt()` maps each platform resource into a regmap and associates it with the corresponding SoC pin range. It then counts top-level child nodes as functions, counts grandchildren as groups, allocates arrays, and parses every function and group. `s32_pinctrl_parse_groups()` reads each group's `pinmux` property into parallel pin ID and SSS arrays.

At runtime, `s32_pmx_set()` validates every pin in a group before programming any of them, then updates the SSS bits for each pin. GPIO requests save the current register value in a list, clear SSS to select GPIO mode, and restore the saved value on GPIO free. GPIO direction updates the input and output buffer enable bits.

Pinconf writes parse generic configs into a mask/value pair with `s32_parse_pincfg()`. Pin-level writes update only requested fields; group writes use overwrite mode that masks all MSCR fields except SSS. Suspend saves register values only for pins with mux or GPIO owners, and resume writes those saved values back.

## Dependencies

The file depends on Linux pinctrl, pinmux, generic pinconf, pinctrl utility helpers, platform resource mapping, regmap MMIO, OF parsing, gpiolib integration hooks, list handling, and spinlocks. It includes `pinctrl-s32.h` for the SoC data contract.

It requires SoC-specific code to pass a valid pin descriptor array and a memory range list whose order matches the platform resources. It also requires device tree pinctrl nodes to use the expected hierarchy: function nodes containing group nodes with `pinmux` properties.

## Integration Points

The exported entry point is `s32_pinctrl_probe()`, called by the S32G2 platform driver. Optional PM entry points `s32_pinctrl_suspend()` and `s32_pinctrl_resume()` are referenced by the SoC driver PM ops.

The core integrates with device tree through `s32_dt_node_to_map()`, which maps each function child and group grandchild to pinctrl mux/config maps. It integrates with GPIO consumers via pinmux GPIO callbacks that force GPIO mode and configure input/output buffers. Regmap integration abstracts each MMIO region while preserving pin-ID based addressing.

## Risks

The resource-to-range ordering is critical. `s32_pinctrl_probe_dt()` assigns platform resource `i` to `mem_pin_ranges[i]`; a mismatch causes valid pin IDs to access the wrong MMIO block. Sparse pin IDs are accepted only if they fall into a listed range, so missing ranges produce `-EINVAL` at mux/config time.

GPIO request tracking allocates one saved config per request and restores the first matching entry on free. Duplicate or unusual request/free sequences could leave stale entries if higher layers misbehave. `s32_pmx_gpio_disable_free()` performs a regmap write while holding the spinlock; if regmap access can sleep for a future backend, that would be unsafe, though this file selects MMIO regmap.

Group pinconf overwrite mode intentionally writes all non-SSS MSCR fields from the parsed config mask. Missing desired properties in a group config may clear fields compared with a narrower update. Slew rate accepts only the values listed in `support_slew`.

## Test/Build Signals

Build signals include successful compilation when `CONFIG_PINCTRL_S32CC=y` and resolution of the common APIs used by SoC drivers. Runtime probe should log initialization, create regmaps for every memory region, parse functions/groups from device tree, and register a pinctrl device with the expected pin count.

Functional validation should cover parsing invalid and valid `pinmux` properties, muxing groups across every memory region, GPIO request/free restoration, input/output direction bits, pin and group configs for pull/open-drain/high-impedance/slew, and suspend/resume save/restore for owned pins.
