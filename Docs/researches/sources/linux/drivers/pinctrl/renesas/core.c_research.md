# Research: sources/linux/drivers/pinctrl/renesas/core.c

## Purpose

This file implements the common platform-driver core for Renesas/SuperH Pin Function Controller data files. It maps platform MMIO and IRQ resources, translates physical register addresses, programs mux configuration registers, registers the pinctrl and optional GPIO layers, handles PSCI suspend/resume register save/restore, and performs debug-time validation of built-in pinmux tables.

## Important APIs and Data Structures

- `sh_pfc_map_resources()` discovers and ioremaps platform MEM resources and stores IRQ resources in `struct sh_pfc`.
- `sh_pfc_phys_to_virt()` maps SoC-data physical register addresses into an ioremapped window.
- `sh_pfc_read_raw_reg()` and `sh_pfc_write_raw_reg()` handle 8-, 16-, and 32-bit register access.
- `sh_pfc_read()` and `sh_pfc_write()` are 32-bit helpers that also honor optional unlock-register semantics on writes.
- `sh_pfc_get_pin_index()` converts an external pin number into an index in the SoC pin array using computed pin ranges.
- `sh_pfc_config_mux()` is the main mux programming API used by the pinctrl/GPIO layers.
- `sh_pfc_init_ranges()` derives contiguous pin ranges and GPIO-capable pin counts from `struct sh_pfc_soc_info`.
- `sh_pfc_of_table[]` and `sh_pfc_id_table[]` bind OF/platform IDs to SoC `struct sh_pfc_soc_info` instances.
- The debug-only `sh_pfc_check_info()` machinery validates pins, groups, functions, register bit ownership, enum uniqueness, drive, bias, ioctrl, data register, and legacy function-GPIO tables.

## Control Flow

`postcore_initcall(sh_pfc_init)` optionally runs table validation and registers `sh_pfc_driver`. Probe obtains `struct sh_pfc_soc_info` from OF match data or a platform ID, allocates `struct sh_pfc`, maps resources, initializes the lock, and calls an SoC-specific `.init()` hook if present. It then initializes suspend state, supplies dummy pinctrl states for non-DT systems, computes pin ranges, registers the pinctrl layer through `sh_pfc_register_pinctrl()`, and finally tries to register GPIO support through `sh_pfc_register_gpiochip()` when enabled.

Mux programming starts with a mark and requested pinmux type. `sh_pfc_config_mux()` walks `pinmux_data` through `sh_pfc_mark_to_enum()`, filters enum IDs by the function/input/output ranges, finds the target config register field with `sh_pfc_get_config_reg()`, and writes the encoded value with `sh_pfc_write_config_reg()`.

For PSCI-capable systems, suspend initialization counts all relevant cfg, drive, bias, and ioctrl registers. Noirq suspend saves them, and noirq resume restores them.

## Dependencies

This file depends on `core.h` and the shared structures declared through `sh_pfc.h`. It calls `sh_pfc_register_pinctrl()` from the sibling pinctrl implementation and conditionally calls `sh_pfc_register_gpiochip()` from `gpio.c`.

It depends on OF, platform-device, I/O, sys_soc, PSCI, and pinctrl machine helpers. Numerous OF/platform match entries are compiled only when the matching `CONFIG_PINCTRL_PFC_*` symbol is enabled, and each entry expects a corresponding externally defined `*_pinmux_info` object from an SoC data file.

## Integration Points

The driver name is `sh-pfc`. OF integration is via compatible strings like `renesas,pfc-emev2`, each mapped to a `struct sh_pfc_soc_info`. Legacy platform integration is via IDs like `pfc-sh7203`.

The core exports internal services to sibling files through `core.h`: raw register access, high-level register access, pin index lookup, and mux configuration. It also integrates with runtime pinctrl consumers through the registered pinctrl device and with gpiolib through optional GPIO chip registration.

## Risks

SoC data tables are trusted heavily. Bad physical register addresses can trip `BUG()` in `sh_pfc_phys_to_virt()`. Incorrect `pinmux_data` ordering or missing enum IDs can make mux programming fail with `-EINVAL` or program incomplete fields. The config-register writer uses read-modify-write plus optional unlock behavior, so wrong masks or unlock metadata can corrupt adjacent functions.

GPIO pin ranges assume SoC pin arrays are sorted by pin number and that pins without GPIO ports come last. Debug validation catches many table problems only in `DEBUG` builds and only for built-in or DT-present tables.

## Test and Build Signals

Build signals include successful linking of all enabled `*_pinmux_info` references, `sh_pfc_register_pinctrl()`, and conditional `sh_pfc_register_gpiochip()`. Runtime probe should log `<soc-name> support registered`.

Debug builds provide strong table-validation signals through `sh_pfc: Checking builtin pinmux tables` and the final error/warning count. Functional tests should cover DT matching, mux selection, GPIO direction/value paths when enabled, suspend/resume register preservation on PSCI systems, and non-DT dummy-state behavior for legacy boards.
