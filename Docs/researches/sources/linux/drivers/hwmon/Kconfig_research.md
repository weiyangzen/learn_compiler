# Research: sources/linux/drivers/hwmon/Kconfig

## Purpose

`drivers/hwmon/Kconfig` defines the configuration menu for Linux hardware monitoring support and the large catalog of hwmon sensor drivers. It controls whether the hwmon subsystem is built, which individual chip/platform drivers are selectable, what buses or subsystems each driver depends on, and which helper libraries are selected or implied when a driver is enabled.

## Important APIs and Data Structures

- `menuconfig HWMON` is the top-level tristate option. It depends on `HAS_IOMEM`, defaults to `y`, and can build the core as module `hwmon`.
- `if HWMON` gates the rest of the file, so individual sensor options are visible only when hwmon support is enabled.
- `config HWMON_VID` is an internal tristate helper used by voltage-ID aware drivers.
- `config HWMON_DEBUG_CHIP` enables debug messages and is consumed by the hwmon Makefile as a compiler flag.
- Most entries are `tristate` `SENSORS_*` options. The selected value determines whether the paired object in `drivers/hwmon/Makefile` is omitted, built-in, or built as a module.
- Dependency expressions constrain drivers to buses and platforms such as `I2C`, `SPI`, `PCI`, `ACPI`, `HAS_IOPORT`, `DMI`, `MFD_*`, `REGMAP_*`, `THERMAL`, `PWM`, `OF`, and architecture symbols.
- `select` statements pull in required helpers such as `REGMAP`, `REGMAP_I2C`, `CRC8`, `BITREVERSE`, `HWMON_VID`, or `WATCHDOG_CORE`.
- `imply` is used where related functionality is useful but not mandatory, such as `THERMAL` for some fan controllers.
- Submenus are integrated with `source "drivers/hwmon/occ/Kconfig"`, `source "drivers/hwmon/peci/Kconfig"`, and `source "drivers/hwmon/pmbus/Kconfig"`.

## Control Flow

Kconfig evaluation starts at `menuconfig HWMON`. If disabled, the body guarded by `if HWMON` is not active. If enabled, the file first declares shared helper/debug symbols, then presents a broad "Native drivers" section containing platform, Super-I/O, I2C, SPI, PCI, MFD, firmware, CPU, memory-module, and SoC monitor drivers.

The file is primarily declarative: dependencies decide visibility and validity, `select` ensures required helper code is included, and help text documents supported hardware and module names. Near the end, ACPI-specific hardware monitor drivers are wrapped in `if ACPI`, creating a separate "ACPI drivers" section only when ACPI support exists.

Three subordinate Kconfig files are included inline for OCC, PECI, and PMBus families. These are integration points where larger driver families maintain their own option sets while still being nested under the hwmon menu.

## Dependencies

The top-level dependency is `HAS_IOMEM`. Individual options depend on many kernel subsystems and platform features, including I2C, SPI/SPI_MASTER, I3C, PCI, ACPI, ACPI_WMI, ACPI_EC, DMI, GPIOLIB, PWM, THERMAL, WATCHDOG, REGMAP, firmware interfaces, MFD parent drivers, architecture symbols such as `X86` or `SPARC64`, and `COMPILE_TEST` for wider build coverage.

## Integration Points

- The direct companion is `drivers/hwmon/Makefile`, where each `CONFIG_*` option maps to one object file or subdirectory.
- The hwmon core and driver modules integrate with userspace through the standard hwmon sysfs ABI, though this Kconfig file only controls inclusion.
- The help text points users toward `sensors-detect` and hwmon documentation for selecting appropriate drivers.
- `HWMON_DEBUG_CHIP` integrates with the Makefile's `ccflags-$(CONFIG_HWMON_DEBUG_CHIP) := -DDEBUG`.
- Included family Kconfig files integrate PMBus, PECI, and OCC driver families into the same top-level menu.

## Risks

- Kconfig/Makefile drift is the main maintenance risk: adding a `config` entry without a matching Makefile object, or adding a Makefile object without a reachable config, produces confusing build behavior.
- `select` bypasses dependency prompts and can force helper symbols on. Misusing it can create invalid configurations if a selected symbol has unmet assumptions.
- `COMPILE_TEST` expands build coverage but can expose drivers on platforms where runtime hardware assumptions do not hold; dependencies must still protect unsafe I/O paths.
- Some options have multiple dependencies on bus, architecture, or parent MFD symbols. Overly strict expressions hide useful test builds; overly loose expressions cause build failures.
- Module-name text in help blocks can become stale when object names change.
- The file is large and alphabetically grouped only loosely, so merge conflicts and duplicate entries are realistic risks.

## Test and Build Signals

- `menuconfig`, `olddefconfig`, and randconfig-style builds are useful to catch malformed dependency expressions.
- Build signals come from enabling representative drivers as built-in and module across I2C, SPI, PCI, ACPI, MFD, and platform-driver categories.
- `HWMON_DEBUG_CHIP=y` should add `-DDEBUG` through the Makefile.
- Subdirectory options from OCC, PECI, and PMBus should appear only through their sourced Kconfig files and build through matching Makefile subdirectory entries.
- A consistency check between `config` symbols here and `obj-$(CONFIG_...)` entries in `drivers/hwmon/Makefile` is valuable for avoiding dead or orphaned options.
