# Research: sources/linux/drivers/mfd/rohm-bd71828.c

## Purpose
This file is the I2C MFD core for ROHM BD71815, BD71828, and BD72720 PMICs. It builds the common register map, IRQ controller, power-key resource, clock output mode setup, and child device registration needed by regulator, RTC, power-supply, GPIO, LED, clock, and gpio-keys subdrivers.

## Important APIs/Data Structures
The main entry point is `bd71828_i2c_probe()`, registered by `module_i2c_driver()`. Important static data includes `bd71815_mfd_cells`, `bd71828_mfd_cells`, and `bd72720_mfd_cells`; per-child IRQ resource arrays for power and RTC blocks; and `bd71815_irq_chip`, `bd71828_irq_chip`, and `bd72720_irq_chip` for regmap-IRQ integration.

`bd72720_regmaps` and `bd72720_do_regmaps()` are the unusual part of the file: BD72720 has two I2C slave addresses, so the driver creates two real regmaps and one wrapper regmap with `regmap_read_wrapper()` and `regmap_write_wrapper()`. Registers at or above `BD72720_SECONDARY_I2C_REG_OFFSET` are unwrapped and routed to the secondary 0x4c client.

## Control Flow
Probe requires an IRQ, chooses variant data from `of_device_get_match_data()`, initializes the appropriate regmap or BD72720 wrapper regmap, adds the regmap IRQ chip, optionally enables the BD72720 main-level IRQ mask register, maps the short-press power-key virtual IRQ into `button.irq`, configures the 32 kHz output via `set_clk_mode()`, and registers MFD children with the IRQ domain. BD71828 can also install `pm_power_off` when the DT node is a system power controller.

## Dependencies
The driver depends on I2C, regmap, regmap-IRQ, MFD core, OF matching, GPIO keys, and ROHM PMIC register definitions from the included MFD headers. BD72720 depends on creating a dummy secondary I2C client. The power-off path intentionally uses raw SMBus helpers because it can run in a no-sleep context.

## Integration Points
Child devices are exposed by MFD cell names such as `bd71828-pmic`, `bd71828-power`, `bd71828-rtc`, `bd72720-gpio`, and `gpio-keys`. Subdrivers consume the regmap through the parent device and receive named IRQ resources through the regmap IRQ domain. The OF compatibles are `rohm,bd71828`, `rohm,bd71815`, and `rohm,bd72720`.

## Risks
The BD72720 wrapper map depends on consistent offset use: secondary-address registers must be accessed through the wrapper, not the raw 0x4c regmap. The static `button` structure is mutated during probe, so concurrent multi-device scenarios would share that state. The `pm_power_off` callback is global and only removed by a devm action. Interrupt tables are dense and variant-specific; wrong register offsets or masks would route faults to the wrong child.

## Test/Build Signals
Useful build coverage is compiling the `rohm-bd71828` I2C driver with regmap-IRQ and MFD enabled. Runtime smoke signals are successful probe logs, child device creation, a populated IRQ domain, power-key event delivery, RTC/power IRQ resource names resolving in subdrivers, and correct behavior when `rohm,clkout-open-drain` is absent, 0, or 1.
