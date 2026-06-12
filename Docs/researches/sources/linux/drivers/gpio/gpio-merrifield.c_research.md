# Research: sources/linux/drivers/gpio/gpio-merrifield.c

## Purpose
This PCI driver binds the Intel Merrifield SoC GPIO controller and delegates most behavior to the shared Tangier GPIO core. It supplies Merrifield-specific GPIO count, pin ranges, PCI resource discovery, IRQ base, and wake register offsets.

## Important APIs/Data Structures
The file uses `struct tng_gpio` from `gpio-tangier.h`. `mrfld_gpio_ranges` maps GPIO ranges to pinctrl pin numbers. `mrfld_gpio_get_pinctrl_dev_name()` resolves the ACPI pinctrl device name for `INTC1002`, falling back to `"pinctrl-merrifield"`.

## Control Flow
`mrfld_gpio_probe()` enables the PCI device, maps BAR1 temporarily to read IRQ and GPIO base values, unmaps BAR1, allocates `struct tng_gpio`, maps BAR0 for controller registers, fills pin range and GPIO/IRQ base metadata, allocates one PCI IRQ vector, stores wake register offsets, and calls `devm_tng_gpio_probe()`. On success it stores the private pointer in PCI driver data.

## Dependencies
The driver depends on PCI managed resource APIs, ACPI lookup, Tangier GPIO helper code and namespace, gpiolib through Tangier, and a PCI ID for Intel device `0x1199`. It expects BAR1 to expose two 32-bit base values and BAR0 to expose the controller register block.

## Integration Points
Pinctrl integration is provided through `priv->pin_info` and the resolved pinctrl device name. Interrupt integration is handled by the Tangier core using `priv->irq`, `priv->info.first`, and the Merrifield wake registers `GWMR_MRFLD`, `GWSR_MRFLD`, and `GSIR_MRFLD`.

## Risks
Failure to find or duplicate the ACPI pinctrl device name can break pin range registration. The driver assumes the BAR1 layout is valid before releasing the mapping. Since behavior is delegated to `devm_tng_gpio_probe()`, regressions in Tangier core semantics affect this file's runtime behavior.

## Test/Build Signals
Build with PCI, ACPI, and GPIO_TANGIER support. Runtime validation is successful PCI probe for device `8086:1199`, BAR mapping, IRQ vector allocation, Tangier probe success, correct registration of 192 GPIOs, and functional pinctrl range mapping against the Merrifield pin controller.
