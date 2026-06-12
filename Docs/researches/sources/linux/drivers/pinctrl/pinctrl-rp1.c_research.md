# Research: sources/linux/drivers/pinctrl/pinctrl-rp1.c

## Purpose

`pinctrl-rp1.c` is the pinctrl, pinmux, pinconf, GPIO, and GPIO IRQ driver for the Raspberry Pi RP1 GPIO unit. It exposes 54 GPIO lines split across three IO banks, with RP1-specific alternate functions, legacy Raspberry Pi pinctrl binding support, pad controls, RIO GPIO data registers, and chained interrupt handling.

The driver is inspired by the BCM2835 pinctrl model but targets RP1's separate GPIO, RIO, and PADS register blocks.

## Important APIs/Data Structures

- `struct rp1_pinctrl` is the controller state. It stores mapped GPIO/RIO/PADS bases, parent IRQs for three banks, per-pin state, pinctrl device, GPIO chip/range, and bank IRQ locks.
- `struct rp1_pin_info` represents one GPIO line. It records line number, bank, bank-local offset, cached function/IRQ type fields, and arrays of `regmap_field` handles for GPIO control, RIO, interrupt enable, and pad fields.
- `struct rp1_iobank_desc` describes bank-local GPIO ranges and register offsets for GPIO, interrupt enable/status, RIO, and PADS blocks.
- Static pin metadata includes `rp1_gpio_pins`, `rp1_gpio_groups`, `rp1_func_names`, `rp1_gpio_pin_funcs`, and `legacy_fsel_map`.
- `rp1_gpio_chip`, `rp1_gpio_irq_chip`, `rp1_pctl_ops`, `rp1_pmx_ops`, and `rp1_pinconf_ops` expose the driver to gpiolib, irqchip, pinctrl, pinmux, and pinconf frameworks.

## Control Flow

Probe maps three MMIO resources for GPIO, RIO, and PADS. It creates three regmaps with access tables, then walks every bank and GPIO line to allocate per-pin `regmap_field` objects with `rp1_gen_regfield()`. Each field array is offset from the bank descriptor and pin offset so later GPIO/pinconf paths can use field helpers instead of open-coded bit math.

After field setup, probe registers pinctrl, configures `gpio_chip.irq` for a chained IRQ model with up to three parent IRQs parsed from OF, registers the GPIO chip, and adds the pinctrl GPIO range.

GPIO direction and value paths use RIO fields. Direction input/output changes RIO OE and forces function select to GPIO. Value reads use RIO input; writes use RIO OUT set/clear registers.

Pinmux selection in `rp1_pmx_set()` translates a requested logical function to an RP1 function-select number for each pin in the group. If the selector is one of the raw alternate function numbers it is used directly; otherwise the per-pin `rp1_gpio_pin_funcs` table is searched. `rp1_set_fsel()` enables input/output pads, configures override fields for disabled or peripheral-controlled output enable, and writes the hardware function select.

Device-tree mapping supports both generic pinctrl bindings and legacy Raspberry Pi properties. Nodes with `brcm,pins` are parsed by `rp1_pctl_dt_node_to_map()`, which maps `brcm,function` values through `legacy_fsel_map`, converts `brcm,pull` to generic bias configs, or uses a string `function` plus generic parsed configs.

GPIO IRQ flow starts in `rp1_gpio_irq_handler()`, which identifies the firing bank by parent IRQ, reads the bank interrupt status register, clears each latched pin event, and dispatches the mapped child IRQ. Type programming maps Linux IRQ trigger types to RP1 edge/level bits and switches the child handler to edge or level handling.

## Dependencies

- Uses gpiolib, gpio irqchip helpers, OF IRQ parsing, platform device resources, regmap and `regmap_field`, pinctrl core, pinmux, generic pinconf, and pinctrl utility helpers.
- Depends on OF compatible `"raspberrypi,rp1-gpio"`.
- Uses three hardware register regions: GPIO control/interrupts, RIO data/OE, and PADS electrical settings.

## Integration Points

- Gpiolib consumers see 54 GPIOs through a single `gpio_chip` labelled `"pinctrl-rp1"`.
- Pinctrl consumers can use named RP1 groups/functions or one-pin GPIO groups; debug output reports current function, logical function name, level, IRQ number, and IRQ type.
- Legacy Raspberry Pi device trees using `brcm,pins`, `brcm,function`, and `brcm,pull` are translated into standard pinctrl maps.
- GPIO IRQs are integrated as child IRQs under up to three parent bank interrupts, with affinity forwarded to the relevant parent IRQ chip when supported.
- The module parameter `persist_gpio_outputs` controls whether freeing a GPIO leaves an output GPIO state intact or returns it to GPIO input.

## Risks

- `rp1_pinctrl_data` is a static global controller instance. That matches a single RP1 controller assumption but would be unsafe for multiple instances.
- In the chained IRQ handler, the status bit index from a bank status register is passed to `rp1_get_pin(chip, bit_pos)` before mapping with `bank->gpio_offset + bit_pos`. For banks beyond zero, this looks bank-local for one access and global for another; this deserves careful validation against hardware status bit numbering.
- Legacy DT handling uses `rp1_gpio_groups[pin].name` in generic string-function paths. Because `rp1_gpio_groups` is not the one-pin GPIO pin array, out-of-range or mismatched names are possible if legacy properties reference arbitrary pin numbers through that path.
- Drive-strength support is restricted to 2, 4, 8, and 12 mA. Other generic values return `-ENOTSUPP`.
- The interrupt type name table indexes by Linux IRQ type constants; it relies on those constants being small and matching initialized entries.

## Test/Build Signals

- Build coverage requires OF, regmap MMIO, gpiolib IRQ helpers, and pinctrl generic config support.
- Probe tests should validate all three resources, regmap init, per-pin field allocation for all 54 pins, pinctrl registration, parent IRQ parsing, GPIO chip registration, and GPIO range addition.
- Functional tests should cover GPIO input/output, function muxing for raw alternate selectors and named functions, legacy `brcm,*` DT maps, generic pinconf maps, pull/drive/schmitt/slew/input/output pad config, GPIO IRQ edge/level types, IRQ ack/enable/disable, and `persist_gpio_outputs` behavior on free.
