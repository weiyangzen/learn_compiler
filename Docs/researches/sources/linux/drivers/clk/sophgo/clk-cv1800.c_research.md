# Research: sources/linux/drivers/clk/sophgo/clk-cv1800.c

## Purpose
Implements the main Sophgo CV1800/CV1810/SG2000 clock-controller driver. It defines the SoC clock tree as static `clk_hw` objects, applies SoC-specific pre-initialization quirks, registers every clock with the common clock framework, and publishes a onecell provider.

## Important APIs/Data Structures
- `struct cv1800_clk_desc` pairs a onecell clock table with an optional `pre_init()` hook.
- `struct cv1800_clk_ctrl` owns the shared spinlock and selected descriptor.
- Large static `clk_hw_onecell_data` tables (`cv1800_hw_clks`, `cv1810_hw_clks`) map DT binding IDs to concrete `clk_hw` objects.
- Uses constructor macros from `clk-cv18xx-ip.h` and `clk-cv18xx-pll.h` to define hundreds of PLL/divider/mux/gate/audio clocks.
- `cv1800_clk_init_ctrl()` is the central registration loop; `cv1800_clk_probe()` is the platform entry point.

## Control Flow
Most of the file is declarative clock-tree construction. At probe time the driver maps registers, fetches match data, allocates `cv1800_clk_ctrl`, runs an SoC-specific `pre_init()` hook if present, then iterates over every populated `clk_hw` entry in the chosen descriptor. For each clock it injects the MMIO base and shared lock into the embedded `cv1800_clk_common`, calls `devm_clk_hw_register()`, and aborts on the first registration failure. After all clocks are registered, it exposes the onecell provider with `devm_of_clk_add_hw_provider()`. The pre-init hooks disable problematic defaults such as A53 clock usage or PLL auto power-down depending on SoC variant.

## Dependencies
- Relies on `clk-cv18xx-common.*` for low-level bit operations and PLL lock polling.
- Relies on `clk-cv18xx-ip.*` and `clk-cv18xx-pll.*` for the clock operation implementations.
- Uses register definitions and clock ID limits from `clk-cv1800.h`.
- Consumes DT compatibles `sophgo,cv1800-clk`, `sophgo,cv1810-clk`, `sophgo,sg2000-clk`, and related variants.

## Integration Points
- Publishes all CV18xx clocks to downstream device-tree consumers via onecell lookup.
- Encodes SoC-variant differences by selecting `cv1800_desc`, `cv1810_desc`, or `sg2000_desc`.
- Depends on firmware-provided root oscillators and on the helper translation units for all runtime clock behavior.

## Risks
- The file is heavily table-driven and large; incorrect parent arrays or register constants can mis-wire many clocks at once.
- Registration aborts on first failure, so a single bad clock prevents the provider from appearing.
- Pre-init modifies hardware state before registration, including disabling A53-related paths and auto power-down; mistakes here affect boot stability, not just rate reporting.

## Test/Build Signals
- Build signal: platform driver `cv1800-clk` plus `MODULE_DEVICE_TABLE(of, ...)`.
- Runtime signal: registration failures log `Couldn't register clock %d - %s`.
- No self-tests exist; practical validation is successful probe, provider export, and sane rates/parents on supported CV18xx/SG2000 hardware or compile-test builds.
