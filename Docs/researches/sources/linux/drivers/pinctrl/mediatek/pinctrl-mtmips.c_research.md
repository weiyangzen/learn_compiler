# Research: sources/linux/drivers/pinctrl/mediatek/pinctrl-mtmips.c

## Purpose

This file is the common pinctrl/pinmux implementation for older Ralink/MediaTek MIPS SoCs. It consumes compact `mtmips_pmx_group` tables supplied by SoC-specific files, registers a pinctrl device, exposes mux groups/functions, and writes mux selections to Ralink system controller GPIO mode registers.

## Important APIs/Data Structures

- `struct mtmips_priv`: driver state containing pin descriptors, function/group indexes, GPIO-mode bookkeeping, and maximum pin count.
- `mtmips_pctrl_ops`: pinctrl operations for group count/name/pins and generic DT pinconf map parsing.
- `mtmips_pmx_group_ops`: pinmux operations for function enumeration, group mapping, mux selection, and GPIO request validation.
- `mtmips_pinctrl_index()`: builds function and group indexes from the SoC table and adds a synthetic `"gpio"` function.
- `mtmips_pinctrl_pins()`: materializes per-function pin arrays, computes `max_pins`, allocates generic pin descriptors named `ioN`, and initializes GPIO eligibility state.
- `mtmips_pinctrl_init()`: exported initialization entry used by RT2880/RT305x/RT3883 drivers.

## Control Flow

`mtmips_pinctrl_init()` validates SoC data, allocates `mtmips_priv`, stores the group table, calls `mtmips_pinctrl_index()`, then calls `mtmips_pinctrl_pins()`. Finally it registers `mtmips_pctrl_desc` with the pinctrl core. When a mux state is selected, `mtmips_pmx_group_enable()` checks whether the group is already enabled, chooses `SYSC_REG_GPIO_MODE` or `SYSC_REG_GPIO_MODE2` depending on shift, clears the group mask, updates GPIO bookkeeping, writes either the group's GPIO value or the requested function value, and commits via `rt_sysc_w32()`.

## Dependencies

- Linux pinctrl, pinconf, pinmux, platform-device, OF, and devm allocation APIs.
- Ralink system-controller helpers from `<asm/mach-ralink/ralink_regs.h>` and SoC helpers from `<asm/mach-ralink/mt7620.h>`.
- Local public data definitions from `pinctrl-mtmips.h`.
- Pinctrl utilities from `../pinctrl-utils.h` and generic pinconf DT helpers.

## Integration Points

- Called by `pinctrl-rt2880.c`, `pinctrl-rt305x.c`, and `pinctrl-rt3883.c`.
- Device tree nodes map through `pinconf_generic_dt_node_to_map_all`; group and function names must match the static SoC tables.
- GPIO requests are allowed only for pins marked as currently in GPIO mux state.
- System-controller writes affect global SoC mux registers shared outside the pinctrl subsystem.

## Risks

- `enabled` flags reject duplicate group use only by logging and returning success, so conflicting state requests may not fail hard.
- GPIO eligibility is tracked in a simple `u8` array derived from mux selection; stale state can reject valid GPIO requests or allow invalid ones if mux writes fail.
- Register selection switches at `shift >= 32`, so group table shifts must be exact.
- Pin descriptors use short generated names with a fixed five-byte buffer; this works for `io0` through `io99` but truncates if future tables exceed two-digit pin names.

## Test/Build Signals

- Build all SoC-specific mtmips pinctrl drivers that call `mtmips_pinctrl_init()`.
- Runtime success is pinctrl registration without allocation/index errors and correct writes to GPIO mode registers when selecting groups.
- DTS pin states should test GPIO mode and at least one non-GPIO mux per SoC table, including groups with multi-bit masks and shifts beyond 31 when present.
