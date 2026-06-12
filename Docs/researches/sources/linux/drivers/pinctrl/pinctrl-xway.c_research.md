# Research: sources/linux/drivers/pinctrl/pinctrl-xway.c

## Purpose
This driver supports Lantiq/Intel XWAY-family GPIO pinmux and pin configuration blocks across ASE, Danube, xRX100, xRX200, and xRX300 SoCs. It describes SoC-specific pins, groups, functions, external interrupt mappings, pin configuration registers, mux register application, and a gpiolib chip.

## Important APIs and Data Structures
The file uses `struct ltq_mfp_pin`, `struct ltq_pin_group`, `struct ltq_pmx_func`, and `struct ltq_pinmux_info` from the Lantiq pinctrl layer, plus local `struct pinctrl_xway_soc`. Macros such as `MFP_XWAY()`, `GRP_MUX()`, and `FUNC_MUX()` compactly define pin capabilities. Operational routines include `xway_pinconf_get()`, `xway_pinconf_set()`, `xway_pinconf_group_set()`, `xway_mux_apply()`, GPIO callbacks, `xway_gpio_to_irq()`, and `pinmux_xway_probe()`.

## Control Flow
Most of the file is static SoC data. At probe, the driver maps the register resource, selects a SoC data block from the OF match table, creates one pin descriptor per GPIO, fills `xway_info` with pins, groups, functions, config parameters, and external interrupt maps, then registers with the generic Lantiq pinctrl helper. It registers a GPIO chip and either relies on a Device Tree `gpio-ranges` property or manually adds a pin range for older descriptions. Mux application writes ALT0/ALT1 bits, while pinconf operations read and write open-drain, pull, and output-direction registers.

## Dependencies
The driver depends on memory-mapped GPIO registers, Lantiq pinctrl infrastructure, Lantiq EIU IRQ mapping through `ltq_eiu_get_irq()`, generic gpiolib helpers, Device Tree compatible strings, and `core_initcall_sync()` ordering for early platform availability.

## Integration Points
It integrates with the Lantiq pinctrl core via `ltq_pinctrl_register()`, with gpiolib through `xway_chip`, with IRQ consumers through `.to_irq`, and with Device Tree through compatibles such as `lantiq,xrx200-pinctrl`. The `lantiq,pull`, `lantiq,open-drain`, and `lantiq,output` properties map to local pinconf parameters.

## Risks
Port 3 uses special register offsets for ALT1, open-drain, pull-enable, and pull-select, so off-by-port errors affect only some pins and can be hard to spot. The global `xway_info` and `xway_chip` assume a single instance. Several deprecated SPI group names remain for compatibility and can complicate DT expectations. Manual fallback pin-range registration must stay consistent with `gpio-ranges`.

## Test and Build Signals
Build validation should cover all referenced Lantiq pinctrl and EIU symbols. Runtime signals include `Init done`, visible GPIO lines, correct muxing for serial/SPI/MDIO/NAND/PCI groups, and valid GPIO-to-IRQ mappings for external interrupt pins. DTs both with and without `gpio-ranges` should be tested.
