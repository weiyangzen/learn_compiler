# Research: sources/linux/drivers/pinctrl/sunxi/pinctrl-sunxi-dt.c

## Purpose

This file implements generic DT-driven Allwinner pinctrl table construction. It lets newer SoC drivers provide bank pin counts and IRQ mux metadata while ordinary pin groups and mux values are read from device tree, then hands a generated `sunxi_desc_pin` table to the traditional Sunxi pinctrl core.

## Important APIs/Data Structures

`INVALID_MUX` marks missing or invalid `allwinner,pinmux` data. `sunxi_pinctrl_dt_read_pinmux()` reads one mux value from a child node, falling back to the last listed value when a group has fewer mux values than pins.

`init_pins_table()` allocates `struct sunxi_desc_pin` entries and backing pin-name storage with devm allocation. It derives names like `PB0` and global pin numbers from `pins_per_bank`, `desc->pin_base`, `SUNXI_PINCTRL_MAX_BANKS`, and `PINS_PER_BANK`.

`prepare_function_table()` counts required functions, allocates one `struct sunxi_desc_function` table, installs `gpio_in`, `gpio_out`, optional IRQ functions, and temporarily uses each pin's `variant` field as a function-slot counter.

`fill_pin_function()` reads DT child `function`, `pins`, and `allwinner,pinmux` properties, detects duplicate/conflicting definitions, and appends function/mux pairs to matching pins. `sunxi_pinctrl_dt_table_init()` is the exported entry point.

## Control Flow

The exported initializer builds pins, prepares per-pin function storage, iterates child DT nodes to add advertised functions, clears temporary `variant` counters, assigns `desc->pins`, and calls `sunxi_pinctrl_init_with_flags()`. Errors return early for no ports, allocation failure, or function-table preparation failure; malformed child groups are warned and skipped per pin.

## Dependencies

The file depends on Linux OF property iteration, OF address/device headers, devm allocation, platform devices, and the shared `pinctrl-sunxi.h` ABI. It is used by compact SoC drivers such as the A523 file in this work item.

## Integration Points

This code is the bridge between DT pin group declarations and the older Sunxi static-table initializer. It integrates with SoC drivers through `pins_per_bank`, `irq_bank_muxes`, a mutable `sunxi_pinctrl_desc`, and flags passed through to `sunxi_pinctrl_init_with_flags()`.

## Risks

`desc->npins` is incremented while building the table, so callers must provide a descriptor in the expected initial state. The `variant` field is deliberately reused as temporary mutable state and must be cleared before handoff. DT mistakes can produce missing functions, invalid mux warnings, or conflict warnings. IRQ bank numbering is inferred while walking pins and depends on `irq_bank_muxes` matching implemented banks.

## Test/Build Signals

There are no local tests. Build signals are successful compilation and export/linkage of `sunxi_pinctrl_dt_table_init()`. Runtime signals are generated pin names matching DT `pins` strings, boot logs without invalid mux or redefinition warnings, successful registration through `sunxi_pinctrl_init_with_flags()`, and working GPIO, mux, IRQ, and bias behavior in DT-driven SoC drivers.
