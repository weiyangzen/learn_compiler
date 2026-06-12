# Research: sources/linux/drivers/pinctrl/nomadik/Kconfig

## Purpose

This Kconfig file declares build-time options for ST-Ericsson ABx500 mixed-signal GPIO/pinctrl support and Nomadik/U8500 SoC pin controllers. It controls whether the common ABx500 driver, AB8500/AB8505 data files, and Nomadik SoC drivers are compiled.

## Important APIs/data structures

- `config PINCTRL_ABX500` enables the common ABx500 family GPIO/pinctrl driver and selects `GENERIC_PINCONF`.
- `config PINCTRL_AB8500` enables AB8500-specific pin tables and depends on `PINCTRL_ABX500`.
- `config PINCTRL_AB8505` enables AB8505-specific pin tables and depends on `PINCTRL_ABX500`.
- `config PINCTRL_NOMADIK` enables the Nomadik pinctrl driver and selects `PINMUX`, `PINCONF`, `GPIOLIB`, and `GPIO_NOMADIK`.
- `config PINCTRL_STN8815` and `config PINCTRL_DB8500` enable SoC-specific Nomadik data files.

## Control flow

The first conditional block is active for `ARCH_U8500` or `COMPILE_TEST` and contains ABx500-related symbols. Selecting `PINCTRL_ABX500` is the prerequisite for selecting either AB8500 or AB8505. The second conditional block is active for `ARCH_U8500`, `ARCH_NOMADIK`, or `COMPILE_TEST` and contains the broader Nomadik pinctrl symbols.

## Dependencies

The ABx500 core depends on `AB8500_CORE`. AB8500 and AB8505 support depend on the common ABx500 symbol and either U8500 architecture or compile-test coverage. Nomadik support depends on OF and pulls in pinmux, pinconf, gpiolib, and the Nomadik GPIO driver.

## Integration points

The symbols defined here are consumed by the local `Makefile` to include `pinctrl-abx500.o`, `pinctrl-ab8500.o`, `pinctrl-ab8505.o`, `pinctrl-nomadik.o`, `pinctrl-nomadik-stn8815.o`, and `pinctrl-nomadik-db8500.o`. The AB8500/AB8505 symbols also control whether initialization prototypes in `pinctrl-abx500.h` resolve to real functions or empty stubs.

## Risks

`PINCTRL_ABX500` is a bool and selects generic pinconf but not `PINMUX` explicitly; it relies on the pinctrl subsystem context and dependencies being sufficient. AB8500/AB8505 data can be built independently, so probe must handle unsupported IDs when a compatible appears without the matching data symbol. The conditional blocks make compile-test coverage available, but architecture-specific MFD dependencies still matter.

## Test/build signals

Build signals include correct object inclusion for each selected symbol, successful stubbing of disabled AB8500/AB8505 init functions, and compile-test coverage outside real U8500/Nomadik builds. Configuration tests should verify that `PINCTRL_AB8500` and `PINCTRL_AB8505` cannot be enabled without `PINCTRL_ABX500`.
