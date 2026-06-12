# Research: sources/linux/drivers/pinctrl/pinctrl-ocelot.c

## Purpose

`pinctrl-ocelot.c` implements the pin controller, GPIO controller, optional GPIO IRQ controller, and extended pin configuration support for several Microsemi/Microchip switch SoC families: Luton, Serval, Ocelot, Jaguar2, ServalT, Sparx5, LAN966x, LAN969x, and LAN9645x. The file is mostly a shared driver core plus large SoC-specific pin capability tables that describe which alternate functions each pin can expose.

The driver registers a Linux pinctrl provider with one group per physical pin, then optionally exposes the same pins through gpiolib and a chained interrupt domain when an IRQ resource exists. Newer variants also expose pin configuration controls for pull-up, pull-down, Schmitt input, drive strength, output level, and input/output enable.

## Important APIs/Data Structures

- `struct ocelot_pin_caps` stores the pin number and two arrays of supported functions. The second array (`a_functions`) lets LAN966x-like variants address alternate modes above the first four options.
- `struct ocelot_pmx_func` is built dynamically by `ocelot_create_group_func_map()` and maps each logical function to the set of pin group names that support it.
- `struct ocelot_pincfg_data` describes SoC-specific bit positions for pull-down, pull-up, drive strength, and Schmitt control in the optional pin configuration regmap.
- `struct ocelot_pinctrl` is the runtime state: device, primary GPIO/pinmux regmap, optional `pincfg` regmap, pinctrl device, `gpio_chip`, function map, register stride metadata, and an ordered workqueue for level IRQ replay.
- `struct ocelot_match_data` wraps a `pinctrl_desc`, optional pinconf bit description, and variant-specific alternate-mode count.
- `ocelot_pmx_ops`, `lan966x_pmx_ops`, and `lan9645x_pmx_ops` select the proper mux encoding and GPIO request behavior for different hardware generations.
- `ocelot_confops` supplies generic pinconf callbacks when a variant has `confops` in its descriptor.
- `ocelot_gpiolib_chip`, `ocelot_irqchip`, and `ocelot_level_irqchip` integrate the same hardware with gpiolib and irqchip.

## Control Flow

Probe begins in `ocelot_pinctrl_probe()`. It allocates `struct ocelot_pinctrl`, obtains the matching `ocelot_match_data`, duplicates the embedded `pinctrl_desc`, creates an ordered workqueue, optionally resets the `"switch"` reset line, computes register strides from the pin count, and maps the primary register block with `ocelot_regmap_from_resource()`. If the descriptor advertises pinconf operations, it maps resource 1 as a separate `pincfg` regmap via `ocelot_pinctrl_create_pincfg()`.

Pinctrl registration is split through `ocelot_pinctrl_register()`. Before calling `devm_pinctrl_register()`, `ocelot_create_group_func_map()` scans every function and every pin capability entry to construct the `function -> groups` tables returned by pinmux callbacks. This avoids manually maintaining group lists for the large SoC tables.

Muxing is handled by `ocelot_pinmux_set_mux()` for two-bit encodings and `lan966x_pinmux_set_mux()` for three-bit encodings. Both call `ocelot_pin_function_idx()` to find the function index for a requested group, then update ALT registers bit-by-bit. `REG_ALT()` accounts for hardware layout differences across pin banks and alternate-mode register strides. GPIO request enable clears ALT bits on most variants so the pin becomes GPIO; LAN9645x's request hook is a no-op, reflecting different hardware semantics.

Pin configuration reads and writes flow through `ocelot_pinconf_get()` and `ocelot_pinconf_set()`. Bias, Schmitt, and drive strength use the optional `pincfg` regmap through `ocelot_hw_get_value()` and `ocelot_hw_set_value()`. Output level and input/output enable are controlled through the primary GPIO output and output-enable registers. Unsupported parameters return `-EOPNOTSUPP`; invalid drive strengths above the encoded range return `-EINVAL`.

GPIO registration is performed by `ocelot_gpiochip_register()`. The gpiolib callbacks read `GPIO_IN`, write `GPIO_OUT_SET`/`GPIO_OUT_CLR`, inspect `GPIO_OE`, and delegate direction changes back through pinctrl where appropriate. If the platform supplies an IRQ, a chained parent handler (`ocelot_irq_handler()`) scans interrupt-identification registers across all banks and dispatches pending lines to the GPIO IRQ domain.

IRQ type selection switches between normal edge handling and a special level IRQ chip. `ocelot_irq_unmask_level()` carefully checks whether the input line remains active, acknowledges stale edge state when possible, re-enables the IRQ, and queues `ocelot_irq_work()` if another level interrupt may have been missed while the line was active.

## Dependencies

The driver depends on the Linux pinctrl, pinmux, pinconf, gpiolib, irqchip, regmap, platform-device, reset, and device-tree subsystems. It uses Ocelot-specific MFD helpers from `<linux/mfd/ocelot.h>`, especially `ocelot_regmap_from_resource()`. Register access is almost entirely through regmap, with a small `ocelot_clrsetbits()` MMIO macro left in the file but not central to the main paths.

Device matching is via `of_device_id` compatible strings such as `"mscc,ocelot-pinctrl"`, `"microchip,sparx5-pinctrl"`, `"microchip,lan966x-pinctrl"`, `"microchip,lan9691-pinctrl"`, and `"microchip,lan96455f-pinctrl"`.

## Integration Points

The pinctrl core consumes `ocelot_pctl_ops`, `ocelot_pmx_ops` variants, and `ocelot_confops`. Device-tree pin configuration is parsed by `pinconf_generic_dt_node_to_map_pin()`. The GPIO core sees a dynamic-base `gpio_chip` labelled `"ocelot-gpio"` with one GPIO per pin. The IRQ core receives an optional GPIO IRQ domain if `platform_get_irq_optional()` returns a parent IRQ.

The SoC data tables are the major integration contract: every `pinctrl_pin_desc` has `drv_data` pointing at an `ocelot_pin_caps`, and the function enum indexes must remain aligned with `ocelot_function_names[]` and the generated function map. Variant descriptors select whether two-bit or three-bit mux encoding is used and whether extended pinconf exists.

## Risks

- ALT register updates are explicitly non-atomic across multiple registers; transient mux states are possible during function changes.
- `ocelot_pinconf_set()` assumes `info->pincfg_data` has useful bit definitions when pinconf operations are enabled; adding a new variant with incomplete pinconf metadata could produce wrong register writes.
- Large hand-maintained pin/function tables are error-prone; a bad enum entry or per-pin capability silently changes advertised mux groups.
- Level IRQ replay uses allocated work items from atomic context. Allocation failure drops the synthetic replay, potentially losing a level interrupt notification until another hardware event occurs.
- `lan9645x_gpio_request_enable()` intentionally does nothing; consumers expecting GPIO request to force mux state must rely on hardware defaults or separate configuration for that variant.

## Test/Build Signals

Build coverage requires enabling the Ocelot pinctrl driver and its dependencies in a kernel configuration that includes pinctrl, gpiolib, regmap, OF, reset, and the Ocelot MFD support. Useful compile signals include warnings in the large SoC pin tables, enum/name array mismatches, and missing compatible data.

Runtime signals include successful probe log `"driver registered"`, pinctrl debugfs showing one group per pin and populated function group lists, gpiod direction/value operations modifying the expected GPIO registers, pinconf reads reflecting configured pull/drive values on variants with resource 1, and GPIO IRQ handling through the chained parent IRQ. Device-tree smoke tests should exercise both older two-bit mux variants and LAN966x/LAN969x three-bit mux variants.
