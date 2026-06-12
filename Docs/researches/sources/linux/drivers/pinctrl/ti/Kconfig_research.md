# Research: sources/linux/drivers/pinctrl/ti/Kconfig

## Purpose

This Kconfig file exposes the TI IO Delay pin configuration driver as `CONFIG_PINCTRL_TI_IODELAY`. The option controls whether the DRA7-family IO delay pinconf implementation in this directory is built.

## Important APIs/Data Structures

- `config PINCTRL_TI_IODELAY` is a `tristate`, so the driver can be built in, built as a module, or disabled.
- The prompt is `"TI IODelay Module pinconf driver"`.
- `depends on OF && (SOC_DRA7XX || COMPILE_TEST)` restricts normal builds to Open Firmware based DRA7 SoC configurations while still allowing broader compile testing.
- It selects `GENERIC_PINCTRL_GROUPS`, `GENERIC_PINMUX_FUNCTIONS`, `GENERIC_PINCONF`, and `REGMAP_MMIO`, matching the implementation's use of generic pinctrl group handling, generic pin configuration, and MMIO-backed regmap.

## Control Flow

Kconfig evaluation determines whether `CONFIG_PINCTRL_TI_IODELAY` is set. When enabled, the sibling Makefile uses this symbol to include `pinctrl-ti-iodelay.o` in the build. The selected generic pinctrl and regmap symbols ensure the driver's referenced helper APIs are present.

## Dependencies

The direct dependencies are OF and either `SOC_DRA7XX` or `COMPILE_TEST`. The selected dependencies are generic pinctrl groups, generic pinmux functions, generic pin configuration, and regmap MMIO support. The help text identifies the target hardware as the IO delay module in the DRA7 SoC family.

## Integration Points

- Integrated with the kernel configuration system as the gate for the TI IO delay driver.
- Integrated with the local Makefile through `obj-$(CONFIG_PINCTRL_TI_IODELAY)`.
- Integrated with compile-test coverage through `COMPILE_TEST`, allowing non-DRA7 build bots to compile the driver.
- Integrated with device-tree based platforms through the OF dependency.

## Risks

- If this option is disabled, DRA7 IO delay pin configuration states cannot be applied even if device tree contains the relevant nodes.
- Removing selected generic helpers would break the implementation at build time.
- The `COMPILE_TEST` path validates compilation only; it does not validate DRA7 register programming.
- The option is specific to DRA7 as written. Additional TI SoCs with different IO delay hardware would need either compatible data support in the driver or a new option.

## Test/Build Signals

Useful build signals are `CONFIG_PINCTRL_TI_IODELAY=y` and `CONFIG_PINCTRL_TI_IODELAY=m` builds with OF enabled. Compile-test builds should confirm the selected generic pinctrl and regmap dependencies are sufficient. Runtime validation requires a DRA7 device tree and the platform driver matching the IO delay compatible string from the implementation.
