# Research: sources/linux/drivers/pinctrl/pinctrl-single.c

## Purpose

`pinctrl-single.c` is a generic Device Tree based Linux pin controller driver for hardware where mux and optional pin configuration bits are stored in one register per pin, or in bit slices inside mux registers. It supports multiple TI/OMAP-style padconf compatibles plus generic `pinctrl-single` and `pinconf-single` bindings, exposing pinctrl, pinmux, optional pinconf, optional wake IRQs, GPIO mux handoff, and noirq suspend/resume context restoration.

## Important APIs and Data Structures

- `struct pcs_device` is the driver instance: MMIO base, register width, function mask/shift/off values, feature flags, generic pin table, GPIO-function ranges, IRQ domain state, pinctrl descriptor, and width-specific read/write callbacks.
- `struct pcs_function` stores a dynamically parsed DT function/group name, mux register/value/mask entries, and optional `struct pcs_conf_vals` pinconf descriptors.
- `struct pcs_func_vals` stores one mux write target: register address, value, and optional mask for bit-per-mux mode.
- `struct pcs_conf_vals` maps generic pin config parameters to register value, enable, disable, and mask fields.
- `struct pcs_soc_data` carries compatible-specific flags and wake IRQ masks; match table entries select OMAP wake quirks, context-loss restoration, and pinconf support.
- Pinctrl framework hooks are `pcs_pinctrl_ops`, `pcs_pinmux_ops`, and `pcs_pinconf_ops`.
- IRQ integration uses `struct pcs_interrupt`, `pcs_irqdomain_ops`, and an `irq_chip` embedded in `struct pcs_device`.

## Control Flow

Probe reads `pinctrl-single,register-width`, optional function mask/off properties, detects `pinctrl-single,bit-per-mux`, maps the MMIO resource, selects 8/16/32-bit accessors, allocates the pin table, registers and initializes pinctrl, parses GPIO function ranges, optionally initializes wake IRQ handling, and enables the pin controller.

DT map creation is demand driven through `pcs_dt_node_to_map()`. It allocates up to two maps, then uses `pcs_parse_one_pinctrl_entry()` for `pinctrl-single,pins` or `pcs_parse_bits_in_pinctrl_entry()` for `pinctrl-single,bits`. The parser creates generic pin groups and functions named after the DT node. If pinconf is enabled, `pcs_parse_pinconf()` appends a group config map with supported generic parameters.

Mux setting flows through `pcs_set_mux()`, which looks up the function data and writes each parsed register value under the raw spinlock. In normal mode it masks with `pcs->fmask`; in bit-per-mux mode it uses the per-entry mask. GPIO requests use `pcs_request_gpio()` to switch a pin to its declared GPIO mux value.

Pinconf get/set first resolves the pin's current function through `pcs_get_function()`, then interprets the function's config table. Bias disable is synthesized by clearing or checking pull-up and pull-down entries. Group config operations iterate per-pin.

Wake IRQ support maps register offsets as hardware IRQs. The shared or chained parent handler calls `pcs_irq_handle()`, which scans registered interrupt registers for the SoC status bit and dispatches through the IRQ domain. Mask/unmask toggles the SoC enable bit in the pad register and calls any platform rearm callback.

Suspend noirq optionally snapshots every pad register for compatibles with context loss, forces pinctrl sleep state, restores the snapshot on resume, and forces the default state.

## Dependencies

- Linux pinctrl core, generic pinmux and pinconf helpers.
- Device Tree parsing helpers from `of.h`, `devicetree.h`, and pinctrl indexed argument parsing.
- Platform MMIO resource management and raw MMIO accessors.
- IRQ core, chained IRQ helpers, and IRQ domains.
- Optional platform data from `linux/platform_data/pinctrl-single.h` for legacy OMAP wake rearm.

## Integration Points

- Compatible strings include generic `pinctrl-single`, `pinconf-single`, TI OMAP/DRA/AM padconf variants, and several non-TI padconf users.
- DT consumers provide child nodes with `pinctrl-single,pins` or `pinctrl-single,bits`; GPIO mux ranges come from `pinctrl-single,gpio-range`.
- `pcs_add_gpio_func()` bridges pinctrl and gpiolib by recording pin ranges that can be switched to GPIO function values.
- IRQ consumers use the created IRQ domain where each hardware IRQ corresponds to a pad register offset.
- System sleep relies on pinctrl sleep/default states plus optional register image restoration.

## Risks

- DT binding correctness is critical: bad register widths, masks, offsets, or missing `#pinctrl-cells` can produce invalid maps or unexpected register writes.
- Bit-per-mux mode rejects pinconf and requires mask alignment to `bits_per_pin`; malformed masks can skip pins or fail parsing.
- Pinconf depends on the currently selected mux function; pins without a mux setting return unsupported config errors.
- Wake IRQ support assumes one interrupt bit per mux register and SoC-specific status/enable masks, so it is not a general-purpose GPIO IRQ implementation.
- Shared IRQ handling and posted MMIO writes require correct locking and mask flushing to avoid lost wake events.

## Test and Build Signals

- Build coverage comes from the `pinctrl-single` platform driver and the referenced pinctrl, pinmux, pinconf, IRQ, and PM APIs.
- Useful runtime signals are probe logs reporting pin count and MMIO size, warnings for legacy `#pinctrl-cells`, and warnings when IRQ initialization falls back to no interrupts.
- DT validation should cover both `pinctrl-single,pins` and `pinctrl-single,bits`, supported register widths, GPIO ranges, optional pinconf properties, and compatible-specific wake IRQ masks.
- Suspend/resume testing matters for `PCS_CONTEXT_LOSS_OFF` compatibles because restoration writes the saved image back to the pad registers.
