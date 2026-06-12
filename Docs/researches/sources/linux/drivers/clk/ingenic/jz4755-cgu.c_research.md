# Research: sources/linux/drivers/clk/ingenic/jz4755-cgu.c

## Purpose
This file defines the JZ4755 CGU clock layout for the generic Ingenic clock engine. Compared with the earlier JZ47xx files, it adds more UARTs, a split external-half clock, video-oriented gates like `tve` and `cim`, and an expanded set of secondary AHB-related gate clocks.

## Important APIs and data structures
- `jz4755_cgu_clocks[]` is the main clock descriptor table.
- `jz4755_cgu_cpccr_div_table` and `jz4755_cgu_pll_half_div_table` encode CPCCR divider fields.
- `JZ4755_CLK_EXT_HALF` models an external-half divider that several peripheral gates use as their root.
- `jz4755_cgu_init()` performs the standard shared-CGU registration flow.

## Control flow
- DT early-init for `ingenic,jz4755-cgu` invokes `jz4755_cgu_init()`.
- The function maps the CGU block, registers every table entry with `cgu.c`, logs failures, and then registers shared syscore PM support.
- Runtime clock operations are handled by the common CGU engine; this file contributes only the static topology and metadata.

## Dependencies
- Shared `cgu.c` and `pm.c`.
- JZ4755 DT binding clock IDs.
- Common clock framework through the shared registration path.

## Integration points
- Compatible string: `ingenic,jz4755-cgu`.
- Comments note that the CGU node may be `simple-mfd`, so the `CLK_OF_DECLARE_DRIVER` path also supports children being probed after the CGU is present.
- Exports gate clocks for multimedia and auxiliary blocks beyond the base peripheral set.

## Risks
- Several parent assignments are explicitly marked “not sure,” especially for `tssi` and `ipu`, so some clock relationships are likely based on inference.
- Unlike some older files, not all core clocks are marked critical even when disabling them would be harmful; that safety policy is somewhat inconsistent.
- The mixture of `EXT`, `EXT_HALF`, `PLL_HALF`, and muxed paths makes it easy to misread rate origins when debugging.

## Test/build signals
- Build signal is successful integration with `ingenic,jz4755-cgu.h` and the shared CGU descriptors.
- Runtime signal is functional registration of the extended gate set, especially MMC, TVE, CIM, and the extra AHB1-related clocks.
- Simple-MFD systems should verify that downstream child devices can probe after this clock provider initializes.
