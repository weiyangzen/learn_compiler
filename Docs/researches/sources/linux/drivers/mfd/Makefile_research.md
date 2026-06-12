# Research: sources/linux/drivers/mfd/Makefile

## Purpose
This Makefile maps MFD Kconfig symbols to object files. For the listed subset it determines whether the PMIC/MFD core drivers are built, and in one case combines multiple source files into a composite object.

## Important APIs and Data Structures
- `88pm860x-objs := 88pm860x-core.o 88pm860x-i2c.o` defines the composite PM860x object.
- Relevant build rules include:
  - `obj-$(CONFIG_MFD_88PM860X) += 88pm860x.o`
  - `obj-$(CONFIG_MFD_88PM800) += 88pm800.o 88pm80x.o`
  - `obj-$(CONFIG_MFD_88PM805) += 88pm805.o 88pm80x.o`
  - `obj-$(CONFIG_MFD_88PM886_PMIC) += 88pm886.o`
  - `obj-$(CONFIG_MFD_AC100) += ac100.o`
  - `obj-$(CONFIG_ABX500_CORE) += abx500-core.o`
  - `obj-$(CONFIG_AB8500_CORE) += ab8500-core.o ab8500-sysctrl.o`
  - `obj-$(CONFIG_MFD_AAT2870_CORE) += aat2870-core.o`

## Control Flow
The Makefile has no runtime path. Kbuild evaluates the `obj-*` variables from `.config`, compiles selected `.c` files, and links built-in or modular objects according to whether the corresponding symbol is `y` or `m`.

The PM860x family is linked as a single logical object from core and I2C helper sources. PM800 and PM805 each compile their own device-specific file plus the shared `88pm80x.o` helper.

## Dependencies
- Depends on the corresponding Kconfig symbols from `sources/linux/drivers/mfd/Kconfig`.
- The AB8500 comment notes ordering: `ab8500-core` needs to come after `db8500-prcmu`, which provides the communication channel.
- Composite object rules depend on standard Linux Kbuild behavior.

## Integration Points
- The Makefile is the direct bridge from configuration symbols to the listed source files.
- It determines shared-code inclusion for 88PM80x and PM860x families.
- The ABX500 and AB8500 rules integrate the generic register access core with the AB8500 chip-specific core and sysctrl child.

## Risks
- Building both `CONFIG_MFD_88PM800` and `CONFIG_MFD_88PM805` as modules or built-ins can include `88pm80x.o` through both rules; Kbuild behavior and symbol ownership should be verified for duplicate objects.
- If `AB8500_CORE` is selected without the required PRCMU object order, the runtime access channel would not be available; the file comment documents this ordering concern.
- Makefile coverage does not ensure child-function drivers are enabled, so a built MFD core may register children that have no drivers.

## Test and Build Signals
- `make drivers/mfd/` with the relevant configs should produce `88pm860x.o`, `88pm800.o`, `88pm805.o`, `88pm886.o`, `aat2870-core.o`, `ab8500-core.o`, `ab8500-sysctrl.o`, `abx500-core.o`, and `ac100.o` as appropriate.
- Build tests should include PM800-only, PM805-only, PM800+PM805, PM860x, ABX500+AB8500, AAT2870, and AC100 configurations.
- Link checks should watch for duplicate shared object inclusion and missing exported symbols.
