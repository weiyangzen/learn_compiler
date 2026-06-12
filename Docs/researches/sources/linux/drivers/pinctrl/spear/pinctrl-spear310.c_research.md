# Research: sources/linux/drivers/pinctrl/spear/pinctrl-spear310.c

## Purpose

This file is the SPEAr310-specific pinmux driver layer. It augments the common SPEAr3xx pinctrl definitions with SPEAr310 groups for EMI chip selects, UART1-5, FSMC, RS485 channels, and TDM. It registers a platform driver for `st,spear310-pinmux` and uses the common SPEAr3xx machine data object.

Unlike SPEAr300 and SPEAr320, this file does not expose selectable board/application modes; it programs direct mux bits from a single pinmux configuration register.

## Important APIs/Data Structures

- `PMX_CONFIG_REG` is the SPEAr310 pinmux configuration register offset, set to `0x08`.
- Each SoC-specific function follows the standard SPEAr structure chain: pin array, `struct spear_muxreg`, `struct spear_modemux`, `struct spear_pingroup`, group-name array, and `struct spear_function`.
- SPEAr310-specific groups/functions include `emi`, `uart1` through `uart5`, `fsmc`, `rs485_0`, `rs485_1`, and `tdm`.
- `spear310_pingroups` combines `SPEAR3XX_COMMON_PINGROUPS` with the SPEAr310-specific groups.
- `spear310_functions` combines `SPEAR3XX_COMMON_FUNCTIONS` with the SPEAr310-specific functions.
- `spear310_pinctrl_probe` updates `spear3xx_machdata` and calls `pmx_init_addr` plus `pmx_init_gpio_pingroup_addr`.

## Control Flow

The static tables are created at compile time. `arch_initcall(spear310_pinctrl_init)` registers the platform driver. When a platform device with compatible `st,spear310-pinmux` appears, `spear310_pinctrl_probe` installs the SPEAr310 group/function arrays into `spear3xx_machdata`.

Probe then initializes mux register addresses with `pmx_init_addr(&spear3xx_machdata, PMX_CONFIG_REG)` and initializes inherited common GPIO-pingroup register addresses through `pmx_init_gpio_pingroup_addr(...)`. It sets `.modes_supported = false` and then delegates registration to `spear_pinctrl_probe`.

During later pinctrl operation, the generic SPEAr core uses the group/function metadata to write `PMX_CONFIG_REG` masks and values. Several SPEAr310 functions are expressed by clearing common SPEAr3xx mux bits to free pads for alternate SoC-specific use.

## Dependencies

The file includes Linux init/platform headers and `pinctrl-spear3xx.h`. It depends on common SPEAr3xx exports: common pin groups/functions, shared `spear3xx_machdata`, common `PMX_*` bit definitions, and helper functions/macros such as `pmx_init_addr`, `pmx_init_gpio_pingroup_addr`, and `spear_pinctrl_probe`.

The generic helper implementations are not researched beyond their use from this file.

## Integration Points

- Device-tree binding: `st,spear310-pinmux`.
- Reuses common SPEAr3xx pin definitions and mux functions from `pinctrl-spear3xx.c` and declarations in `pinctrl-spear3xx.h`.
- Exposes SPEAr310-specific serial, memory, and telecom functions to board pinctrl states.
- Inherited GPIO pingroups are retained and have their register addresses initialized against the SPEAr310 `PMX_CONFIG_REG`.
- The driver is registered early by `arch_initcall`, which is appropriate for pinctrl providers needed by other platform devices during boot.

## Risks

- The shared `spear3xx_machdata` object is mutated in probe, so concurrent or mixed SPEAr3xx variant instances would be unsafe.
- Several mux values are zero, meaning the function is selected by clearing common mux bits. That pattern is easy to misread as no-op data even though it is active mux programming.
- Function group names for RS485 are `rs485_0` and `rs485_1` rather than consistently suffixed with `_grp` in their group arrays. Consumers must use the exact names from the source.
- The file relies on common GPIO metadata from `spear3xx_machdata`; incorrect base address initialization would break GPIO transitions.

## Test/Build Signals

- Compile testing should include common SPEAr3xx symbols and this driver together.
- Boot testing should verify a `st,spear310-pinmux` node probes and reports `.modes_supported = false` behavior.
- Pinmux tests should cover one common function, one UART, one memory function, and one RS485/TDM group.
- GPIO request tests should validate that inherited common GPIO pin groups use the SPEAr310 register base at `0x08`.
