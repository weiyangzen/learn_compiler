# Research: sources/linux/drivers/pinctrl/sunxi/pinctrl-sun55i-a523.c

## Purpose

This file is the Allwinner Sun55i A523 main pin controller platform driver. Unlike the older SoC files in this group, it does not spell out every pin and alternate function in C. It supplies compact bank-size and IRQ mux metadata to the generic DT-driven table builder in `pinctrl-sunxi-dt.c`, then registers the resulting controller through the shared Sunxi pinctrl core.

## Important APIs/Data Structures

The key data is `a523_nr_bank_pins`, which declares the implemented pin count for banks PA through PK, with PA absent and PB-PK populated. `a523_irq_bank_map` maps ten IRQ-capable banks, and `a523_irq_bank_muxes` declares mux value 14 for the interrupt function on PB through PK. `a523_pinctrl_data` is a mutable `struct sunxi_pinctrl_desc` containing IRQ-bank count, IRQ-bank map, `irq_read_needs_mux = true`, and `io_bias_cfg_variant = BIAS_VOLTAGE_PIO_POW_MODE_SEL`.

The driver uses `sunxi_pinctrl_dt_table_init()` rather than `sunxi_pinctrl_init()`, passing `SUNXI_PINCTRL_NEW_REG_LAYOUT | SUNXI_PINCTRL_ELEVEN_BANKS` as flags.

## Control Flow

`a523_pinctrl_probe()` is called by the platform bus after matching `allwinner,sun55i-a523-pinctrl`. Probe delegates all table construction to `sunxi_pinctrl_dt_table_init()`, which generates pin descriptors from bank sizes, augments them with functions from child DT nodes, adds IRQ functions from the mux table, and finally invokes the shared Sunxi pinctrl registration path.

## Dependencies

The file depends on Linux platform device, OF matching, module/builtin platform-driver helpers, and the shared `pinctrl-sunxi.h` declarations. Its functional correctness also depends on DT child nodes providing `pins`, `function`, and `allwinner,pinmux` properties consumed by the generic DT builder.

## Integration Points

The OF match table binds the driver to A523 pinctrl nodes. The descriptor integrates with Sunxi IRQ handling through bank maps and mux values, and with voltage-bias configuration through the PIO power-mode selector variant. The new register-layout and eleven-bank flags must agree with the shared Sunxi register access code.

## Risks

Bank counts, IRQ map order, and IRQ mux value 14 are hardware contract data; an off-by-one here would generate incorrect pin names, IRQ numbers, or register offsets for every downstream consumer. Because functions are supplied by DT, incomplete or inconsistent DT pin groups become runtime warnings or missing mux options rather than compile-time table errors.

## Test/Build Signals

There are no local self-tests. Useful signals are successful compilation with `pinctrl-sunxi-dt.c` linked, successful platform-driver binding for `allwinner,sun55i-a523-pinctrl`, and boot logs without missing pin, invalid mux, or pin-function redefinition warnings from the DT table builder.
