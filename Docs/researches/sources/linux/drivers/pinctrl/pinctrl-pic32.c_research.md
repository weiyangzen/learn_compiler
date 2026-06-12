# Research: sources/linux/drivers/pinctrl/pinctrl-pic32.c

## Purpose

`pinctrl-pic32.c` implements Microchip PIC32MZDA pin control, peripheral pin select muxing, GPIO, pin configuration, and GPIO interrupt support. The file contains two platform drivers: one for the SoC-wide pinctrl/PPS register block and one for individual GPIO port banks. Both are registered with `arch_initcall()`.

The pinctrl side exposes fixed PIC32 pins, named peripheral functions, and per-pin groups with possible input/output PPS register mappings. The GPIO side exposes 10 banks of up to 16 pins each and wires PIC32 change-notification hardware into gpiolib's IRQ domain support.

## Important APIs/Data Structures

- `struct pic32_function` maps a function name to allowed group names.
- `struct pic32_pin_group` represents one pin group and points to a NULL-terminated array of `pic32_desc_function` entries for that pin.
- `struct pic32_desc_function` binds a function name to a PPS register offset and mux value.
- `struct pic32_gpio_bank` stores bank MMIO base, bank instance, `gpio_chip`, and clock.
- `struct pic32_pinctrl` stores the PPS register base, pinctrl device, static pin/function/group tables, static GPIO bank array, and the pinctrl clock.
- `pic32_mpp_bindings[]` adds custom pinconf properties `microchip,digital` and `microchip,analog`.
- `pic32_pinmux_ops`, `pic32_pinconf_ops`, and `pic32_pinctrl_ops` implement pinctrl-facing behavior.
- `pic32_gpio_irq_chip` and `pic32_gpio_banks[]` implement GPIO and interrupt behavior for each bank.

## Control Flow

The pinctrl platform driver matches `"microchip,pic32mzda-pinctrl"`. `pic32_pinctrl_probe()` allocates runtime state, maps the PPS register resource, enables the controller clock, assigns the large static pin/function/group tables, attaches the custom pinconf parameter table to `pic32_pinctrl_desc`, and registers the pinctrl device.

The GPIO platform driver matches `"microchip,pic32mzda-gpio"`. `pic32_gpio_probe()` reads the required `microchip,gpio-bank` property, validates it against the static bank array, maps that bank's port registers, obtains the parent IRQ, enables the bank clock, configures the bank's `gpio_irq_chip`, and registers the bank with `devm_gpiochip_add_data()`.

Mux selection is performed by `pic32_pinmux_enable()`. It obtains the requested group's `pic32_desc_function` array, searches for a function name matching the requested `pic32_function`, and writes the function's mux value directly to the described PPS register offset. Unsupported function/group combinations return `-EINVAL`.

GPIO request enable clears the analog select bit (`ANSEL`) for the requested GPIO, making it digital. Direction and data operations use PIC32's set/clear aliases through `PIC32_SET()` and `PIC32_CLR()` macros from platform data. Inputs set `TRIS`; outputs write the requested level and clear `TRIS`.

Pinconf get/set functions operate on bank-local registers derived from `pin / PINS_PER_BANK`. They support pull-up (`CNPU`), pull-down (`CNPD`), digital/analog mode (`ANSEL`), open drain (`ODCU`), input enable (`TRIS`), and output level via the GPIO direction-output path.

GPIO IRQ handling uses PIC32 change-notification registers. Startup forces the line to input and unmasks it. `pic32_gpio_irq_set_type()` programs rising and/or falling enable registers plus edge mode; only edge triggers are supported. The chained handler reads `CNF_REG`, filters pending bits through `pic32_gpio_get_pending()`, and dispatches child IRQs with `generic_handle_domain_irq()`.

## Dependencies

The driver depends on Linux clock, GPIO, IRQ, OF, pinctrl, pinmux, pinconf, platform-device, seq_file, and PIC32 platform-data helpers. It includes `pinctrl-pic32.h` for register offsets and uses `PIC32_SET()`/`PIC32_CLR()` macros from `<linux/platform_data/pic32.h>`.

The code relies on static SoC tables generated in the same file and on the GPIO banks being globally shared between pinctrl and GPIO platform instances. Device-tree supplies separate nodes for the pinctrl block and each GPIO bank.

## Integration Points

Device-tree pinctrl clients use the pinctrl driver to select peripheral functions and pin configuration states. Gpiolib consumers use the per-bank GPIO devices, and pinctrl GPIO request hooks connect GPIO usage to digital pad setup. IRQ consumers use the child IRQ domains installed by each GPIO bank.

The header `pinctrl-pic32.h` is tightly coupled to this source: mux table entries reference the input/output PPS register offset macros, while GPIO and pinconf code use port register offsets from the same header.

## Risks

- `pic32_gpio_irq_set_type()` stores `irqd_to_hwirq(data)` in `mask` but does not wrap it in `BIT()`, unlike the surrounding GPIO register code. If the IRQ core passes a bit index, this may program the wrong CNEN/CNNE bits.
- `pic32_gpio_get_pending()` uses `(mask && cnne_fall)` where `(mask & cnne_fall)` appears intended. As written, any nonzero falling-enable register can mark all status bits pending.
- The pinctrl and GPIO drivers share a static `pic32_gpio_banks[]` array. Probe order and multi-instance assumptions are therefore important.
- `pic32_pinconf_get(PIN_CONFIG_LEVEL)` reports whether the pin is configured as output, not the actual output level; this may surprise generic pinconf users.
- `pic32_gpio_set()` writes to `PORT_REG` set/clear aliases rather than `LAT_REG`; this depends on platform semantics and could be wrong if output latch writes are required.

## Test/Build Signals

Build coverage should enable PIC32 platform data, pinctrl, gpiolib, IRQ, and clock support. Compile checks should catch missing register macros from `pinctrl-pic32.h` and API drift in custom pinconf parameter registration.

Runtime testing should verify pinctrl registration, group/function enumeration, PPS writes for representative input and output functions, GPIO request analog-to-digital conversion, GPIO direction/value reads and writes across multiple banks, and IRQ behavior for rising, falling, and both-edge triggers. The IRQ mask issues above warrant focused hardware or instrumentation tests around `CNEN_REG`, `CNNE_REG`, and `CNF_REG` handling.
