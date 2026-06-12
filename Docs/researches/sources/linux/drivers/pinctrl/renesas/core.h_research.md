# Research: sources/linux/drivers/pinctrl/renesas/core.h

## Purpose

This header is the private interface for the Renesas/SuperH PFC common core. It connects `core.c`, `gpio.c`, and the pinctrl implementation by declaring shared helper functions and the pin-range structure used after SoC pin tables are normalized.

## Important APIs and Data Structures

- `struct sh_pfc_pin_range` stores an inclusive contiguous pin-number range with `u16 start` and `u16 end`.
- `sh_pfc_register_gpiochip(struct sh_pfc *pfc)` registers optional gpiolib support.
- `sh_pfc_register_pinctrl(struct sh_pfc *pfc)` registers the pinctrl-facing part of the common driver.
- `sh_pfc_read_raw_reg()` and `sh_pfc_write_raw_reg()` access an already mapped register with an explicit width.
- `sh_pfc_read()` and `sh_pfc_write()` access SoC physical register addresses through the PFC window mapping.
- `sh_pfc_get_pin_index()` maps a pin number to an index in `pfc->info->pins`.
- `sh_pfc_config_mux()` programs mux fields for a mark and pinmux type.

## Control Flow

The header does not execute code, but it defines the call boundaries for the common flow. `core.c` owns probe, resource mapping, mux programming, and range setup. `gpio.c` calls the raw register helpers, pin index helper, and mux configuration helper to expose GPIO and legacy function-GPIO operations. The pinctrl implementation calls the same core helpers when consumer states request a pin function or GPIO direction.

## Dependencies

The header includes `<linux/types.h>` for fixed-size integer types and local `sh_pfc.h` for `struct sh_pfc` and related PFC data structures. It assumes all users share the same private Renesas PFC structure definitions.

## Integration Points

`core.h` is the internal integration seam between common PFC files. It is not a public kernel API. SoC data files such as `pfc-emev2.c` normally include `sh_pfc.h` directly and provide static data; procedural users include `core.h` when they need helper functions.

## Risks

Changing a prototype here affects multiple common-driver objects. The helpers expose low-level register access and mux programming, so misuse by sibling files can bypass higher-level validation. `sh_pfc_pin_range` uses 16-bit endpoints, matching current PFC pin numbering assumptions; any future SoC with larger pin numbers would need this checked.

## Test and Build Signals

Compile success across `core.o`, `gpio.o`, and `pinctrl.o` is the primary signal. Prototype mismatches show up immediately as compiler errors. Runtime signals are indirect: correct GPIO registration, pin range mapping, and mux programming depend on these declared helpers matching their implementations.
