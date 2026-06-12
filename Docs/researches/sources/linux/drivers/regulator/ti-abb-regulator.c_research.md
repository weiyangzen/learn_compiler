# Research: sources/linux/drivers/regulator/ti-abb-regulator.c

## Purpose
This file implements a platform regulator driver for Texas Instruments SoC Adaptive Body Bias (ABB) hardware. Instead of controlling a normal voltage rail, it exposes ABB operating points as regulator voltage selectors so OPP changes can switch the SoC body-bias mode between nominal bypass, forward body bias, and reverse body bias.

## Important APIs and Data Structures
- `struct ti_abb_info` stores per-selector ABB mode (`opp_sel`) and optional LDOVBB override `vset`.
- `struct ti_abb_reg` describes SoC-specific register offsets and bit masks for ABB setup and control registers.
- `struct ti_abb` owns the regulator descriptor, MMIO bases, optional efuse and LDOVBB override windows, timing data, and the currently selected table index.
- `ti_abb_rmw()`, `ti_abb_wait_txdone()`, and `ti_abb_clear_all_txdone()` are local MMIO helpers for masked writes and transition completion polling.
- Regulator ops are centered on `ti_abb_set_voltage_sel()` and `ti_abb_get_voltage_sel()`, with voltage listing handled by the regulator framework table.

## Control Flow
Probe allocates `struct ti_abb`, maps the ABB register base plus optional efuse and LDOVBB resources, reads static SoC register data from the OF match, obtains regulator init data, initializes timing, parses the ABB table, enables the ABB SR2 block, and registers the regulator.

`ti_abb_init_table()` parses `ti,abb_info` tuples into a voltage table and `ti_abb_info` entries. When efuse MMIO is present, efuse bits can override the device-tree ABB recommendation and LDOVBB vset. The function also derives min and max voltage constraints from the table.

On a selector change, `ti_abb_set_voltage_sel()` validates the selector, skips no-op transitions, and calls `ti_abb_set_opp()`. That function clears stale transition status, programs FBB/RBB setup bits, optionally programs LDOVBB override before non-bypass transitions, triggers `opp_change`, waits for `TRANXDONE`, clears completion status, and only then clears LDOVBB override for bypass mode.

## Dependencies
- Platform device and OF bindings provide compatible data, MMIO resources, `ti,abb_info`, `ti,settling-time`, and `ti,clock-cycles`.
- The Linux clock framework supplies the clock used to calculate SR2 wait count timing.
- Regulator core APIs provide descriptor registration and selector-based voltage semantics.
- Optional efuse and LDOVBB resources affect mode and vset selection.

## Integration Points
- Integrates as a platform driver named `ti_abb`.
- Device-tree compatible entries supply `struct ti_abb_reg` masks for specific TI ABB instances.
- OPP or CPU voltage-management code can use the regulator API to select voltage entries that map to ABB states.
- The interrupt/status MMIO base is polled directly rather than using a Linux IRQ handler.

## Risks
- The LDOVBB programming sequence is explicitly order-sensitive; changing pre/post-transition placement can cause VBB glitches.
- `ti,abb_info` must be a multiple of six cells and masks must be valid for `__ffs()` use.
- Initial `current_info_idx` is unknown, so the first transition assumes bootloader state may not match Linux state.
- Polling loops use microsecond delays up to `settling_time`; bad timing properties can cause false timeouts or long stalls.

## Test and Build Signals
- Build with the TI ABB regulator platform driver and OF support enabled.
- Probe-time validation should cover missing or malformed `ti,settling-time`, `ti,clock-cycles`, and `ti,abb_info`.
- Runtime tests should switch across nominal, fast, and slow OPP selectors and confirm `TRANXDONE` clears.
- Hardware tests should verify efuse-derived overrides and LDOVBB vset sequencing on platforms that expose those resources.
