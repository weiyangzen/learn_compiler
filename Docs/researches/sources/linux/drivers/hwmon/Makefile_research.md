# Research: sources/linux/drivers/hwmon/Makefile

## Purpose

`drivers/hwmon/Makefile` maps hwmon Kconfig symbols to the object files and subdirectories that implement hardware monitoring drivers. It is the build-system counterpart to `drivers/hwmon/Kconfig`: once configuration resolves `CONFIG_HWMON` and individual `CONFIG_SENSORS_*` options, this Makefile determines which objects are compiled into the kernel or built as modules.

## Important APIs and Data Structures

- `obj-$(CONFIG_HWMON) += hwmon.o` builds the hwmon core.
- `obj-$(CONFIG_HWMON_VID) += hwmon-vid.o` builds the voltage-ID helper.
- `obj-$(CONFIG_SENSORS_...) += ...o` entries map each sensor Kconfig symbol to one driver object.
- Composite object syntax is used for `nct6775-objs := nct6775-platform.o`, with `obj-$(CONFIG_SENSORS_NCT6775) += nct6775.o` selecting the composite module.
- Subdirectory entries `obj-$(CONFIG_SENSORS_OCC) += occ/`, `obj-$(CONFIG_SENSORS_PECI) += peci/`, and `obj-$(CONFIG_PMBUS) += pmbus/` delegate family-specific builds to nested Makefiles.
- `ccflags-$(CONFIG_HWMON_DEBUG_CHIP) := -DDEBUG` injects debug compilation for drivers in this directory when the Kconfig debug option is enabled.

## Control Flow

Kbuild evaluates this file after configuration. For each `obj-$(CONFIG_*)` assignment, `y` adds the object to built-in compilation, `m` builds it as a module where possible, and unset values omit it. The file begins with core hwmon objects, then ACPI drivers, then native drivers. A comment notes that `asb100` and `w83781d` are ordered early because they can override other drivers' addresses.

The rest of the file is a long registry of individual driver objects. Most entries are one-to-one mappings between Kconfig symbols and `.o` files. Some object names differ from symbols to reflect driver naming conventions, such as `CONFIG_SENSORS_ARM_SCMI` mapping to `scmi-hwmon.o`, `CONFIG_SENSORS_ASPEED_G6` mapping to `aspeed-g6-pwm-tach.o`, and Surface/Lenovo/QNAP style drivers mapping to descriptive file names.

At the end, family subdirectories are conditionally included, and the debug compiler flag is applied.

## Dependencies

This Makefile depends on Kbuild semantics and the configuration symbols defined by `drivers/hwmon/Kconfig` and sourced family Kconfig files. It assumes corresponding `.c` files or subdirectory Makefiles exist for every selected object. It also depends indirectly on each driver's own include and subsystem dependencies being modeled correctly in Kconfig, because the Makefile itself does not validate bus, architecture, or helper requirements.

## Integration Points

- The primary integration point is `drivers/hwmon/Kconfig`; every active object selection should be reachable from a Kconfig symbol.
- The hwmon core object `hwmon.o` integrates the directory with the kernel hwmon subsystem.
- Family directories `occ/`, `peci/`, and `pmbus/` integrate nested driver sets.
- `HWMON_DEBUG_CHIP` connects Kconfig to C preprocessor state via `-DDEBUG`.
- Driver object ordering matters for at least the early Super-I/O entries called out in the comment.

## Risks

- Symbol/object mismatch is the major risk. A Kconfig symbol without a Makefile line will never build; a Makefile line without a Kconfig symbol is effectively dead unless selected elsewhere.
- Object-name drift during file renames can break module builds while Kconfig still appears valid.
- Ordering changes around drivers that probe overlapping addresses can alter runtime binding behavior.
- Composite object declarations require the aggregate target and component list to stay aligned; adding more `nct6775` components would require updating `nct6775-objs`.
- `ccflags-$(CONFIG_HWMON_DEBUG_CHIP)` applies directory-wide. That is intended for debug builds, but it can increase log noise across many drivers.
- Subdirectory config symbols must align with their sourced Kconfig files; otherwise nested driver families may disappear or fail to build.

## Test and Build Signals

- Build the hwmon core with `CONFIG_HWMON=y` and as a module to validate `hwmon.o`.
- Enable representative drivers across ACPI, I2C, SPI, PCI, MFD-backed, platform, and subdirectory families to catch missing object files.
- Enable `CONFIG_HWMON_DEBUG_CHIP=y` and verify drivers compile with `DEBUG` defined.
- Run configuration consistency checks comparing `CONFIG_*` symbols in this Makefile with declarations in `drivers/hwmon/Kconfig` and the sourced subdirectory Kconfig files.
- Module packaging should be checked for entries where help text advertises a module name that differs from the object basename.
