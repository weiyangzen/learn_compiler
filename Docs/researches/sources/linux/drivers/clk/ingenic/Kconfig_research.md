# Research: sources/linux/drivers/clk/ingenic/Kconfig

## Purpose
This Kconfig file defines the build-time feature surface for Ingenic clock support. It groups CGU and TCU clock drivers under a dedicated menu, exposes one boolean option per supported SoC family, and wires the common helper object and the TCU clock block into the kernel configuration system.

## Important APIs and data structures
- `config INGENIC_CGU_COMMON` is the silent anchor that pulls in shared CGU support.
- `config INGENIC_CGU_<SOC>` entries (`JZ4740`, `JZ4755`, `JZ4725B`, `JZ4760`, `JZ4770`, `JZ4780`, `X1000`, `X1830`) each select `INGENIC_CGU_COMMON`.
- `config INGENIC_TCU_CLK` enables the Timer/Counter Unit clock driver and selects `MFD_SYSCON`.
- The file uses `default MACH_*` rules so SoC-specific kernel builds auto-enable the matching driver.

## Control flow
- Kconfig evaluation presents the “Ingenic SoCs drivers” menu when building for MIPS or under `COMPILE_TEST`.
- Selecting any SoC-specific CGU option causes `cgu.o` and `pm.o` to become reachable through the common symbol selected here.
- Enabling `INGENIC_TCU_CLK` makes the TCU driver available independently from the CGU selections.

## Dependencies
- Architecture symbols such as `MACH_JZ4740`, `MACH_X1000`, and `MACH_INGENIC`.
- `COMPILE_TEST` for cross-architecture build coverage.
- `MFD_SYSCON` for the TCU clock driver’s syscon/regmap integration.

## Integration points
- Directly drives the object lists in `drivers/clk/ingenic/Makefile`.
- Couples each DT clock driver to SoC build selections used by MIPS Ingenic platforms.
- Acts as the only menu-level documentation for what clock blocks each option covers.

## Risks
- Because most entries are `bool`, unsupported module builds are intentionally excluded; that simplifies early boot use but reduces flexibility.
- Any new SoC file added without matching Kconfig and Makefile updates becomes unreachable.
- Help text is concise and generic, so naming drift between compatible strings, DT bindings, and config symbols would be easy to miss.

## Test/build signals
- Build signal is that the proper objects appear when the matching `CONFIG_INGENIC_*` symbols are enabled.
- `COMPILE_TEST` support is an explicit signal that these drivers are expected to keep building outside native Ingenic/MIPS configurations.
- There are no runtime checks here; misconfiguration shows up as missing clock providers or missing objects in the final kernel image.
