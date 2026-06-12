# Research: sources/linux/drivers/pinctrl/sunxi/pinctrl-sunxi.c

## Purpose
This file is the shared Allwinner/sunXi PIO pin controller implementation. It turns SoC-specific `struct sunxi_pinctrl_desc` tables into Linux pinctrl, pinmux, pinconf, GPIO, and GPIO-backed IRQ services. The driver also handles bank regulator enable/disable, IO bias voltage selection, debounce programming, and old-vs-new sunXi register layout differences.

## Important APIs/Data Structures
Key entry point: `sunxi_pinctrl_init_with_flags()` allocates `struct sunxi_pinctrl`, maps MMIO, builds groups/functions, registers pinctrl, registers a GPIO chip, creates the IRQ domain, and installs chained IRQ handlers.

Core operation tables are `sunxi_pctrl_ops`, `sunxi_pmx_ops`, and `sunxi_pconf_ops`. GPIO callbacks are installed directly in `gpio_chip`, including direction, get/set, DT xlate, and `to_irq`.

The central runtime object is `struct sunxi_pinctrl`, defined in the companion header. It holds MMIO base, descriptor, pinctrl device, GPIO chip, regulator refs, IRQ domain, IRQ arrays, spinlock, variant flags, and layout-specific register offsets/field widths.

Important helpers include `sunxi_mux_reg()`, `sunxi_data_reg()`, `sunxi_dlevel_reg()`, `sunxi_pull_reg()`, function lookup helpers, DT parsing helpers, and IRQ register helpers from the header.

## Control Flow
Probe-style flow enters `sunxi_pinctrl_init_with_flags()`, initializes layout constants from flags, allocates `irq_array`, and calls `sunxi_pinctrl_build_state()`. State construction filters pins/functions by variant, builds one group per usable pin, counts named functions, associates function names with groups, and fills IRQ hwirq-to-pin mappings for `irq` functions.

Device tree pin states are parsed by `sunxi_pctrl_dt_node_to_map()`. It accepts generic `function`, `pins`, `drive-strength`, and bias properties, with fallback to legacy `allwinner,*` properties. For each valid pin, it emits mux and optional config maps.

Pinmux selection resolves a requested function/group back to the descriptor function and writes the mux value. GPIO direction requests use the `gpio_in` and `gpio_out` functions. Pinconf get/set maps generic drive and bias parameters onto drive-level and pull registers.

GPIO IRQ setup maps GPIO offsets through descriptor `irq` functions into the linear IRQ domain. `sunxi_pinctrl_irq_request_resources()` locks the GPIO as an IRQ, moves disabled pins through GPIO input when needed, then muxes them to interrupt mode. The chained parent handler reads per-bank status bits and dispatches child IRQs with `generic_handle_domain_irq()`.

## Dependencies
This file depends on Linux pinctrl, pinmux, pinconf, GPIO, IRQ domain/chained IRQ, platform device, OF, clock, regulator, slab, and MMIO APIs. It includes `dt-bindings/pinctrl/sun4i-a10.h`, the local pinctrl core header, and `pinctrl-sunxi.h`.

The SoC-specific data is external: per-SoC drivers provide pin/function descriptors, flags, irq bank counts/maps, and IO bias policy via `struct sunxi_pinctrl_desc`.

## Integration Points
Exports the common initialization routine used by sunXi SoC pinctrl drivers. It registers with the kernel pinctrl core via `devm_pinctrl_register()`, with gpiolib through `gpiochip_add_data()` and `gpiochip_add_pin_range()`, and with irqdomain through `irq_domain_create_linear()`.

Device tree consumers bind through pinctrl maps parsed from `function`/`pins` or legacy `allwinner,function`/`allwinner,pins`. GPIO consumers use three-cell GPIO specifiers. IRQ consumers use the IRQ domain xlate path with bank, pin, and trigger type cells.

Regulator integration uses per-bank supplies named `vcc-p<bank letter>`, and IO bias configuration depends on regulator voltage.

## Risks
The driver relies on descriptor accuracy: wrong mux values, irqbank/irqnum values, pin bases, or variant bits can silently route pins or interrupts incorrectly.

`sunxi_pctrl_dt_node_to_map()` logs unknown pins/functions and continues, which can produce fewer maps than requested rather than failing the whole state. That behavior is compatibility-friendly but can hide incomplete DT states.

Register layout flags alter bank stride, pull offset, drive-level width, Bank K offset, and power-mode register selection. A wrong flag changes almost every computed MMIO address.

Regulator reference handling is per bank and tied to pin request/free. Mismatched pinctrl ownership or failed regulator operations can leave banks unpowered or keep supplies enabled longer than expected.

IRQ paths depend on mux state changes and parent IRQ ordering. The code masks and clears banks before installing chained handlers, but incorrect irq bank maps or debounce properties can affect wake and interrupt delivery.

## Test/Build Signals
Build coverage comes from SoC drivers selecting/compiling this common file and from the exported `sunxi_pinctrl_init_with_flags()` signature matching descriptor users. Runtime probe logs `initialized sunXi PIO driver` on success.

Useful validation signals include successful pinctrl registration, GPIO chip registration, GPIO-to-IRQ mapping, parent IRQ acquisition for every `irq_banks` entry, regulator acquisition for requested banks, and DT pin states that exercise both generic and legacy property names.
