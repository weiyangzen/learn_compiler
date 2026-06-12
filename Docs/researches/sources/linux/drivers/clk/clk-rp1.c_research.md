# Research: sources/linux/drivers/clk/clk-rp1.c

## Purpose
This is the descriptor-driven clock controller for the Raspberry Pi RP1 multifunction chip. It registers a broad tree of PLL cores, primary and secondary PLL outputs, phase outputs, fixed/fractional peripheral clocks, and two variable-source placeholder clocks used to represent externally managed DSI byte clocks.

## Important APIs/Data Structures
The runtime anchor is `struct rp1_clockman`, which owns the MMIO base, regmap, spinlock, and onecell provider. Every clock is described by `struct rp1_clk_desc`, paired with type-specific metadata such as `struct rp1_pll_core_data`, `struct rp1_pll_data`, `struct rp1_pll_ph_data`, or `struct rp1_clock_data`. Static descriptors and parent tables encode the whole topology in `clk_desc_array[]`, while clock behavior is split across dedicated `clk_ops` sets for PLL cores, PLL outputs, PLL secondary dividers, normal clocks, and variable-source placeholders.

## Control Flow
`rp1_clk_probe()` allocates one large `rp1_clockman`, maps registers, builds a regmap, iterates `clk_desc_array[]`, and calls each descriptor's registration callback to populate the onecell provider. After registration it caches pointers to the audio PLL and I2S descriptors plus the external crystal parent, then exports the tree with `devm_of_clk_add_hw_provider()`. Runtime rate selection is sophisticated: generic clocks search all parents for the closest achievable rate, some clocks support fractional divisors, PLL cores compute 24-bit fractional feedback values, and the audio/I2S path special-cases parent-rate coupling so `clk_i2s` can drive `pll_audio_core` and `pll_audio` coherently.

## Dependencies
The driver depends on platform MMIO, regmap-mmio, the common clock framework, and RP1 DT binding indices from `raspberrypi,rp1-clocks.h`. It also assumes the hardware register map exposed by the RP1 platform matches the large set of static register definitions in this file.

## Integration Points
Consumers bind through a onecell OF provider on `compatible = "raspberrypi,rp1-clocks"`. The two `clksrc_mipi*_dsi_byteclk` pseudo-clocks are explicit integration points for display/DSI drivers that must push an externally determined byte-clock rate back into the RP1 clock tree. GPCLK outputs also integrate with a shared `GPCLK_OE_CTRL` gate register to expose physical output pins.

## Risks
The file is heavily metadata-driven and uses many static global descriptors and cached global pointers, which effectively assumes a single RP1 clock controller instance. Complex cross-clock behavior in the audio/I2S path is correct but fragile because it relies on cached rates and special cases rather than a more explicit composite model. The descriptor table also contains many sparse parent arrays and maximum-frequency constraints, so mistakes in static data can silently produce wrong parent choices or reject valid requests.

## Test/Build Signals
This is a normal `module_platform_driver()` with one OF compatible. Good runtime signals are successful registration of all indexed clocks and stable rate propagation through dependent consumers like Ethernet, PWM, and display blocks. The file contains no self-tests, so real validation depends on bring-up across diverse RP1 peripherals and clock-rate requests.
