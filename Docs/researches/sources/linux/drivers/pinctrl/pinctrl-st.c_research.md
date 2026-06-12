# Research: sources/linux/drivers/pinctrl/pinctrl-st.c

## Purpose

`pinctrl-st.c` implements the STMicroelectronics STi pin controller and GPIO bank driver. It registers SoC PIO banks as GPIO chips, exposes pin groups/functions parsed from Device Tree, programs mux and pin configuration through syscon/regmap fields, supports retiming configuration, and provides GPIO interrupt handling for both per-bank and IRQ-mux wiring styles.

## Important APIs and Data Structures

- `struct st_pinctrl` is the controller state: pinctrl device, GPIO banks, parsed functions/groups, syscfg regmap, SoC data, and optional IRQ mux base.
- `struct st_gpio_bank` represents one 8-pin PIO bank with MMIO base, gpio chip, gpio range, PIO control fields, IRQ edge emulation state, and a spinlock.
- `struct st_pio_control` groups regmap fields for mux alternate selection, output enable, pull-up, open-drain, and retime state.
- `struct st_pctl_data` describes SoC register layout and retime style, including delay tables and syscfg offsets.
- `struct st_pmx_func`, `struct st_pctl_group`, and `struct st_pinconf` hold parsed functions, pin groups, per-pin mux values, and packed ST-specific pin configuration.
- `st_pctlops`, `st_pmxops`, `st_confops`, `st_gpio_template`, and `st_gpio_irqchip` connect the driver to pinctrl, pinmux, pinconf, gpiolib, and IRQ core.

## Control Flow

`st_pctl_probe()` allocates descriptors and state, then calls `st_pctl_probe_dt()`. The DT probe first counts GPIO-bank and function children, allocates arrays, obtains the `st,syscfg` regmap, looks up compatible-specific data, optionally maps an `irqmux` resource and installs a chained mux handler, creates pin descriptors, registers each GPIO bank, parses syscfg fields, and parses function/group child nodes.

GPIO-bank registration maps bank MMIO, fills the gpio chip template, initializes the pinctrl GPIO range, and configures IRQ integration if the bank has an IRQ resource. IRQ-capable banks attach `st_gpio_irqchip`; the optional top-level IRQ mux dispatches status bits to affected banks.

DT function parsing expects non-GPIO child nodes containing group children, each with a `st,pins` subnode. Each pin entry encodes bank phandle, offset, mux value, direction, and optional retime fields. `st_pctl_dt_node_to_map()` turns a group node into one mux-group map plus one pin config map for each pin in the group.

Mux setting uses `st_pmx_set_mux()` to iterate the selected group's pins and write each alternate function nibble via `st_pctl_set_function()`. GPIO direction forces alt function zero and then programs the PIO direction registers through SET/CLR PC registers.

Pinconf setting writes OE, PU, and OD bits plus retime fields. Retiming has two layouts: packed shared bitfields per bank or dedicated per-pin registers. Delay arguments are mapped to the nearest supported delay from SoC data tables.

GPIO IRQ type programming uses hardware level detection and software edge emulation. The handler repeatedly evaluates `(PIN ^ PCOMP) & PMASK`, toggles comparator polarity for edge-configured lines, filters fake half-edges when needed, and dispatches child IRQs.

## Dependencies

- Platform driver and OF resource parsing.
- Pinctrl, pinmux, pinconf, gpiolib, and GPIO IRQ framework.
- `syscon_regmap_lookup_by_phandle()` and `regmap_field` for shared syscfg registers.
- MMIO access to PIO bank registers and optional IRQ mux status register.
- STi-compatible Device Tree layout with GPIO-bank children, function children, and `st,pins` pin tuples.

## Integration Points

- Compatible strings cover STiH407 SBC, front, rear, and flash pinctrl variants, selecting `stih407_data` or `stih407_flashdata`.
- GPIO banks are added independently and linked back to pinctrl through `pinctrl_add_gpio_range()`.
- Pinctrl consumers reference parsed function and group child nodes; each group receives its own pin config maps.
- IRQ consumers use the gpiochip IRQ domain for bank pins; parent interrupts may be direct per bank or multiplexed by the controller-level `irqmux`.
- Syscfg regmap fields are shared register slices, so this driver coordinates pinmux/pinconf with other syscon users through regmap.

## Risks

- DT shape is strict and driver-specific; malformed `st,pins` tuples, missing GPIO banks, or missing `st,syscfg` prevent probe.
- `st_pctl_dt_calculate_pin()` depends on GPIO bank phandles and gpiochip base/range values being registered before function parsing.
- Retiming setup errors are easy to miss because `st_parse_syscfgs()` calls `st_pctl_dt_setup_retime()` without propagating its return value.
- Software edge emulation relies on repeated level/comparator toggling and may be sensitive to fast signal transitions.
- Several register reads/writes ignore return values from regmap fields, which can hide syscfg access failures after probe.

## Test and Build Signals

- Build signals include successful compilation of pinctrl, gpiolib, IRQ, syscon, and regmap-field APIs.
- Runtime probe logs report number of banks, functions, groups, per-bank addition, and generated map information.
- DT tests should cover the four compatible variants, both no-IRQ and IRQ-mux/per-bank IRQ wiring, valid `st,pins` formats, and `st,retime-pin-mask`.
- Functional testing should verify GPIO direction/value, alternate mux selection, pinconf readback, retime delay selection, and edge IRQ behavior.
