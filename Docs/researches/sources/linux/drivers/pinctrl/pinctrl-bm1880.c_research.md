# Research: sources/linux/drivers/pinctrl/pinctrl-bm1880.c

## Purpose
This is the Bitmain BM1880 SoC pinctrl driver. It exposes BM1880 MIO pins, static pin groups, mux functions, and generic pin configuration controls backed by the SoC pinmux/pad register block.

## Important APIs/Data Structures
- `struct bm1880_pinctrl` stores MMIO base, pinctrl device, group table, function table, and pinconf metadata.
- `struct bm1880_pctrl_group` defines named groups with pin arrays.
- `struct bm1880_pinmux_function` defines function name, supported groups, mux value, and mux-field metadata.
- `struct bm1880_pinconf_data` stores per-pin drive-strength field width.
- Large static tables define `bm1880_pins`, `bm1880_pctrl_groups`, `bm1880_pmux_functions`, and `bm1880_pinconf`.

## Control Flow
`bm1880_pinctrl_probe()` allocates driver data, maps the platform MMIO resource, points at the static tables, registers the pinctrl descriptor, and stores platform drvdata. Pinctrl callbacks return static group metadata. Pinmux writes a two-bit mux selector for each pin in the chosen group at `BM1880_REG_MUX + ((pin >> 1) << 2)`, using helper macros to account for even/odd pin field placement. Pinconf get/set reads the same register region and handles pull-up, pull-down, bias disable, Schmitt input, slew rate, and drive strength. Group pinconf set iterates over all pins in the group.

## Dependencies
- Platform MMIO, OF matching, Linux pinctrl, pinmux, pinconf generic helpers, and `pinctrl-utils`.
- Includes pinctrl internals `core.h` for framework interaction.
- Compatible string is `bitmain,bm1880-pinctrl`.

## Integration Points
- Registers as a platform driver through `arch_initcall`, making it available early in boot.
- Device-tree mapping uses `pinconf_generic_dt_node_to_map_all`, so DT child nodes can describe function and configuration together.
- Pinctrl framework consumers select static group/function names defined in this file.

## Risks
- The file has large static pin/group/function tables; table ordering, mux values, and pin arrays must remain synchronized.
- Drive-strength encoding distinguishes narrow and wide fields; invalid mA values return `-EINVAL`.
- `bm1880_pinconf_cfg_get()` uses a boolean extraction for drive bits before calling the decoder, which may underreport multi-bit drive values if the hardware field width exceeds one bit.
- Unsupported pinconf parameters are warned and skipped in set, not treated as fatal.
- No GPIO chip is registered here; GPIO behavior depends on other BM1880 support.

## Test/Build Signals
- Build signal is compilation with platform, OF, MMIO, and pinctrl enabled.
- Runtime signals include successful early driver registration, MMIO mapping, pinctrl registration, DT mux application for representative groups, bias/slew/Schmitt/drive configuration reads and writes, and invalid drive-strength rejection.
