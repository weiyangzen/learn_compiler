# Research: sources/linux/drivers/clk/versatile/Kconfig

## Purpose
This Kconfig menu defines build-time switches for ARM reference-design clock drivers covering ICST oscillators, SP810 timer muxes, and Versatile Express OSC devices.

## Important APIs/Data Structures
- `config CLK_ICST` enables ICST-based reference board clocks and selects `REGMAP_MMIO`.
- `config CLK_SP810` enables the SP810 system controller timer clock mux driver.
- `config CLK_VEXPRESS_OSC` enables the Versatile Express OSC platform driver and selects `REGMAP_MMIO`.

## Control Flow
- The menu becomes visible only when `HAS_IOMEM` and either `ARM`, `ARM64`, or `COMPILE_TEST` are true.
- Symbol selection influences which objects in the local Makefile are linked.

## Dependencies
- `CLK_VEXPRESS_OSC` depends on `VEXPRESS_CONFIG`.
- `CLK_SP810` defaults to `y` on ARM Versatile Express.
- `CLK_ICST` and `CLK_VEXPRESS_OSC` both require regmap MMIO support.

## Integration Points
- These symbols gate compilation of `clk-icst.o`, `clk-versatile.o`, `clk-sp810.o`, and `clk-vexpress-osc.o`.
- Downstream board support relies on the right symbol being enabled for DT `compatible` matches to succeed.

## Risks
- `CLK_ICST` is `bool`, not modular, so deployments cannot load it dynamically.
- Misconfigured Kconfig leaves DT clock nodes present but without matching drivers or init hooks.

## Test/Build Signals
- Primary build signal is whether the corresponding objects appear in the local Makefile.
- `COMPILE_TEST` support makes this menu suitable for build coverage outside target hardware.
