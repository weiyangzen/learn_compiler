# Research: sources/linux/drivers/pinctrl/spear/pinctrl-spear3xx.h

## Purpose

This header defines the common SPEAr3xx pinmux interface shared by the SPEAr300, SPEAr310, SPEAr320, and common SPEAr3xx source files. It centralizes the base PMX bit masks, extern declarations for common pin groups and functions, convenience macros for composing variant group/function arrays, and the shared `spear3xx_machdata` declaration.

The header is the contract between `pinctrl-spear3xx.c` and the variant drivers.

## Important APIs/Data Structures

- `PMX_*_MASK` macros define the common SPEAr3xx pinmux register bits for PWM, FIRDA, I2C, SSP chip select, SSP, MII, GPIO0 pins, UART0 modem, UART0, and timer groups.
- Extern `struct spear_pingroup` declarations expose common groups such as `spear3xx_firda_pingroup`, `spear3xx_i2c_pingroup`, `spear3xx_mii_pingroup`, GPIO0 pin groups, UART0 groups, and timer groups.
- `SPEAR3XX_COMMON_PINGROUPS` expands to a comma-separated list of addresses for all common pingroup objects. Variant drivers insert this macro at the beginning of their pingroup arrays.
- Extern `struct spear_function` declarations expose common functions such as FIRDA, GPIO0, I2C, MII, SSP, timers, and UART0.
- `SPEAR3XX_COMMON_FUNCTIONS` expands to a comma-separated list of addresses for all common function objects.
- `extern struct spear_pinctrl_machdata spear3xx_machdata;` exposes the shared machine-data object that variant drivers populate.

## Control Flow

The header has no runtime control flow. It participates in compile-time composition. `pinctrl-spear3xx.c` defines the declared symbols. Variant drivers include this header, use the common array macros, mutate `spear3xx_machdata` in their probe functions, and then pass the machine data to the shared SPEAr pinctrl probe.

## Dependencies

The header includes `pinctrl-spear.h`, which supplies the SPEAr pinctrl data-structure definitions used in the extern declarations. It also depends on standard C preprocessor inclusion guards.

The values of the PMX masks are self-contained in this header. The report does not inspect `pinctrl-spear.h`; its role is inferred from included type names.

## Integration Points

- Common implementation: `pinctrl-spear3xx.c` must define every extern symbol declared here.
- Variant implementations: `pinctrl-spear300.c`, `pinctrl-spear310.c`, and `pinctrl-spear320.c` use this header to include common groups/functions and to access `spear3xx_machdata`.
- Generic SPEAr core integration is indirect through the `struct spear_*` types and the machine data object.
- The mask definitions form the shared hardware register contract for all SPEAr3xx variants.

## Risks

- The common group/function macros are positional lists, so adding, removing, or reordering entries changes every variant's registered order.
- Extern declarations must stay synchronized with definitions in `pinctrl-spear3xx.c`; otherwise builds fail or variants miss common functions.
- A wrong mask value in this header affects every SPEAr3xx variant, not just one file.
- Sharing one `spear3xx_machdata` extern encourages mutable global state across variant drivers.

## Test/Build Signals

- Header correctness is primarily verified by compiling all SPEAr3xx variant drivers.
- Build failures would catch missing extern definitions, renamed common symbols, or type mismatches.
- Runtime pinctrl listings on each variant should show the groups and functions named by the common macros.
- Hardware tests for any common function, such as UART0 or I2C0, validate both this header's mask definitions and the common implementation that uses them.
