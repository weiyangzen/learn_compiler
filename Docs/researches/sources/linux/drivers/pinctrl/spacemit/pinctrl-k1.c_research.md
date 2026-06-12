# Research: sources/linux/drivers/pinctrl/spacemit/pinctrl-k1.c

## Purpose

This file implements the SpacemiT K1/K3 pinctrl driver. It covers register offset mapping, DT group parsing, mux programming, GPIO mux requests, generic pin configuration, external IO voltage switching through APBC syscon, K1/K3 drive-strength tables, pin descriptors, OF matching, and built-in platform driver registration.

## Important APIs/Data Structures

`struct spacemit_pinctrl` holds device state, pinctrl descriptor, locks, MMIO base, and optional APBC regmap. `struct spacemit_pinctrl_data` supplies per-SoC pins, per-pin data, pin-to-register-offset callbacks, pin-to-IO-power-domain callbacks, and drive config. `struct spacemit_pinctrl_dconf` stores drive and Schmitt masks plus 1.8 V/3.3 V drive-strength tables. `struct spacemit_pin` stores pin ID, flags, and GPIO mux function. Operation tables are `spacemit_pctrl_ops`, `spacemit_pmx_ops`, and `spacemit_pinconf_ops`.

## Control Flow

Probe obtains match data for K1 or K3, maps MMIO resource 0, optionally locates `spacemit,apbc`, enables `func` and `bus` clocks, registers pinctrl, and enables it. DT parsing creates groups/functions from child `pinmux` arrays, resolves each encoded pin, and verifies external-IO groups have a legal `power-source`. Mux set preserves non-mux register bits and updates `PAD_MUX`; GPIO request writes the pin's GPIO mux function. Pinconf set converts generic settings into a register value, optionally switches external IO power domains, preserves mux bits, and writes the rest of the pad register.

## Dependencies

The file depends on `pinctrl-k1.h`, Linux clk, regmap, syscon, OF, pinctrl, pinmux, pinconf, mutex, and raw spinlock APIs. Device tree must provide compatible strings (`spacemit,k1-pinctrl` or `spacemit,k3-pinctrl`), register resource, clocks named `func` and `bus`, and optionally `spacemit,apbc`.

## Integration Points

Kconfig/Makefile build this driver through `CONFIG_PINCTRL_SPACEMIT_K1`. Runtime integration is via `builtin_platform_driver`, generic pinctrl DT bindings using child `pinmux` arrays and generic pinconf properties, and optional APBC syscon writes for voltage switching. GPIO integration uses `.gpio_request_enable`.

## Risks

Several paths check `if (!pin)` even though pin 0 is valid in both K1 and K3 tables; pinconf get/set for pin 0 may be rejected. `spacemit_pctrl_dt_node_to_map` returns early on several allocation/validation errors without freeing the allocated map. External IO drive-strength programming needs both a valid `power-source` and APBC regmap; without APBC, voltage switching silently becomes a no-op after a warning. Slew-rate logic can reject configurations that conflict with drive-derived values. `spacemit_request_gpio` writes only `gpiofunc`, potentially clearing other pad config bits.

## Test/Build Signals

Build signals include successful compile with selected generic pinctrl/pinmux/pinconf infrastructure and clock/syscon/regmap APIs. Runtime tests should probe both compatible strings, parse groups with fixed and external IO pins, verify pin 0 behavior, test mux preservation, GPIO request paths, pull-up/down/disable, drive strength for both voltages, Schmitt settings, slew-rate conflict handling, and optional APBC voltage switching.
