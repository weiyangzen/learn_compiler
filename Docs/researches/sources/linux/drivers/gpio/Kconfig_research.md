# Research: sources/linux/drivers/gpio/Kconfig

## Purpose
This Kconfig file defines the GPIO subsystem's configuration menu and a large catalog of GPIO controller, expander, virtual, and debugging driver symbols. It gates the generic GPIO library, userspace ABIs, helper libraries, interrupt-chip integration, firmware backends, and bus/category-specific GPIO drivers.

## Important APIs/data structures
- Top-level symbols: `GPIOLIB_LEGACY`, `HAVE_SHARED_GPIOS`, and `menuconfig GPIOLIB`.
- Core feature symbols include `GPIOLIB_FASTPATH_LIMIT`, `OF_GPIO`, `GPIO_ACPI`, `GPIOLIB_IRQCHIP`, `GPIO_SHARED`, `DEBUG_GPIO`, `GPIO_SYSFS`, `GPIO_SYSFS_LEGACY`, `GPIO_CDEV`, `GPIO_CDEV_V1`, `GPIO_GENERIC`, `GPIO_REGMAP`, and `GPIO_SWNODE_UNDEFINED`.
- Shared helper-library symbols include `GPIO_MAX730X`, `GPIO_IDIO_16`, `GPIO_I8255`, `GPIO_TANGIER`, `GPIO_SYSCON`, and `GPIO_REG`.
- Driver menus group symbols by hardware access path: memory-mapped GPIO drivers, port-mapped I/O drivers, I2C expanders, MFD expanders, PCI expanders, SPI expanders, USB expanders, virtual GPIO drivers, and debugging utilities.
- Dependency/select clauses encode subsystem integration, such as `select GPIOLIB_IRQCHIP`, `select GPIO_GENERIC`, `select GPIO_REGMAP`, `select REGMAP_*`, `select CONFIGFS_FS`, and bus dependencies like `I2C`, `SPI_MASTER`, `PCI`, `USB`, `HAS_IOMEM`, and `HAS_IOPORT`.

## Control flow
Configuration starts with `GPIOLIB`; all subsequent driver menus are inside `if GPIOLIB`, so disabling GPIO support hides the driver catalog. Core ABI and helper options are declared first, then drivers are organized by access model. Each symbol contributes dependencies and selected helper subsystems that Kconfig uses to compute valid configurations before Kbuild uses matching `CONFIG_GPIO_*` values.

The memory-mapped menu is gated by `HAS_IOMEM` and contains SoC/platform controllers, many with architecture or `COMPILE_TEST` dependencies. The port-mapped menu is gated by `X86 && HAS_IOPORT`. I2C, PCI, SPI, and USB menus are gated by their bus subsystems. MFD expanders depend on parent MFD/PMIC symbols. Virtual and debug menus expose synthetic, aggregation, simulator, and test/analyzer drivers.

## Dependencies
- Kconfig language features: `menuconfig`, `config`, `menu`, `depends on`, `select`, `default`, `def_bool`, `tristate`, `bool`, `range`, `help`, and `endif`.
- Architecture/platform symbols such as `ARCH_ASPEED`, `ARCH_BCM2835`, `ARCH_ROCKCHIP`, `X86`, `ARM64`, `OF`, `ACPI`, `COMPILE_TEST`, and many SoC-specific symbols.
- Subsystem symbols from IRQ, regmap, MFD, pinctrl, firmware, configfs, debugfs, PCI, I2C, SPI, USB, virtio, and platform support.
- Downstream GPIO Makefiles and driver sources consume the `CONFIG_GPIO_*` symbols declared here.

## Integration points
- This is the central configuration topology for `drivers/gpio`; it determines which GPIO sources are built by the surrounding Makefile hierarchy.
- Core ABI symbols enable userspace interfaces such as `/dev/gpiochipN` and deprecated sysfs GPIO.
- `GPIOLIB_IRQCHIP` and related selects integrate GPIO controllers with IRQ domains and interrupt handling.
- Helper symbols such as `GPIO_GENERIC` and `GPIO_REGMAP` provide reusable implementation layers selected by many concrete drivers.
- Virtual/test symbols integrate with configfs, debugfs, IRQ simulation, and self-test tooling.

## Risks
- Many drivers use `select`, so enabling a leaf driver can force helper subsystems on without all transitive runtime assumptions being obvious.
- Some defaults are architecture-dependent or default to parent MFD/firmware symbols, changing build coverage across platforms.
- Deprecated ABIs (`GPIO_SYSFS`, `GPIO_CDEV_V1`, `GPIO_MOCKUP`) remain configurable for compatibility.
- Large menu scope makes merge conflicts likely when adding drivers alphabetically in the correct section.
- `COMPILE_TEST` broadens build coverage but may expose drivers on platforms where runtime use is impossible.

## Test/build signals
- Kconfig validation should parse this file without unmet direct dependencies or recursive selects.
- Build-matrix coverage should include `GPIOLIB=n`, core GPIO with character device ABI, memory-mapped drivers under `HAS_IOMEM`, port I/O drivers under `X86 && HAS_IOPORT`, and bus-expander menus for I2C/SPI/USB/PCI.
- `COMPILE_TEST` builds are important for architecture-gated drivers.
- Runtime signals are indirect: selected symbols should cause corresponding GPIO driver objects to build and expose expected GPIO chips, IRQ domains, configfs/debugfs entries, or userspace ABIs.
