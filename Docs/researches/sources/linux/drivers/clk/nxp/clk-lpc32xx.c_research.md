# Research: sources/linux/drivers/clk/nxp/clk-lpc32xx.c

## Purpose
Implements the full LPC32xx clock subsystem, including system-control-block clocks, PLLs, muxes, dividers, composite peripheral clocks, DDR/USB special cases, and a second provider for USB-controller-local clocks.

## Important APIs/Data Structures
- `clk_proto[]` names the logical clocks and their parent topology, while `clk_hw_proto[]` provides the hardware-specific implementation template for each clock.
- Custom structs `lpc32xx_clk`, `lpc32xx_pll_clk`, `lpc32xx_usb_clk`, `lpc32xx_clk_mux`, `lpc32xx_clk_div`, and `lpc32xx_clk_gate` back specialized `clk_ops`.
- The file implements custom rate logic for PLL397x, HCLK PLL, USB PLL, DDRAM, UART dividers, USB clocks, read-only dividers, muxes, and gated mask-style clocks.
- `lpc32xx_clk_register()` converts the protocol tables into actual registered clocks, including composite clocks.
- `lpc32xx_clk_init()` registers the SCB provider, applies divider quirks, sets the USB PLL to 48 MHz, and forces ARM/HCLK/VFP on; `lpc32xx_usb_clk_init()` registers the USB-local provider.

## Control Flow
The SCB init path validates external oscillator parents, maps the system-control block, creates a regmap, applies startup quirks that prevent zero dividers from aliasing gate bits, registers every logical clock from the static tables, exports a one-cell provider, and performs a few policy actions such as disabling NAND MLC/SLC defaults. The USB init path separately maps the USB controller block and registers the local USB clocks offset within the same metadata tables.

## Dependencies
Depends on regmap over MMIO, DT bindings for LPC32xx clock IDs, external 32 kHz and main oscillator parents, and a large amount of custom CCF glue inside this file. USB clocks additionally depend on a second MMIO region for controller-specific status/control bits.

## Integration Points
This file is the central provider for LPC32xx root, bus, peripheral, storage, UART, PWM, test, ADC, and USB clocks. It also splits USB-controller-local clocks into a distinct OF provider so the controller block can expose additional child clocks without duplicating topology logic.

## Risks
The driver encodes a large topology in parallel metadata tables, so maintaining consistency between enum values, `clk_proto[]`, and `clk_hw_proto[]` is critical. Several clocks are modeled with custom semantics because raw register fields overlap gates, muxes, or busy status bits; subtle mistakes there produce valid builds but incorrect runtime rates or hangs.

## Test/Build Signals
Build coverage is `CONFIG_ARCH_LPC32XX`. Runtime validation should include successful registration of both providers, correct external-parent rate checks, working USB 48 MHz setup, accurate UART/PWM/ADC derived rates, and stable boot with ARM/HCLK/VFP left enabled.
