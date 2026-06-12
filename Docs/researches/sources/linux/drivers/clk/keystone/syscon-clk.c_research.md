# Research: sources/linux/drivers/clk/keystone/syscon-clk.c

## Purpose
This file implements a small syscon-backed gate-clock provider for TI K2/K3 style SoCs. It registers one or more simple bit-controlled clocks from a memory-mapped syscon region and exports them as normal `clk_hw` providers, with optional parent propagation.

## Important APIs and data structures
- `struct ti_syscon_gate_clk_priv` stores `clk_hw`, regmap pointer, register offset, and the gate bit mask.
- `struct ti_syscon_gate_clk_data` is the static per-clock description used by each compatible.
- `ti_syscon_gate_clk_enable()`, `..._disable()`, and `..._is_enabled()` manipulate one bit through regmap helpers.
- `ti_syscon_gate_clk_register()` creates one clock instance, optionally synthesizing a `name:parent` style clock name when a parent is present.
- `ti_syscon_gate_clk_probe()` is the platform-driver entry point.

## Control flow
- Probe selects a static clock-data table from the matched compatible, maps the single MMIO resource, and wraps it in a regmap.
- It counts the table entries, checks parent clock requirements for special cases like `ti,am62-audio-refclk`, then allocates a onecell provider container.
- Each table entry is registered with `ti_syscon_gate_clk_register()`.
- If only one clock exists, the driver exports a simple provider; otherwise it exports a onecell provider.

## Dependencies
- Common clock framework, platform devices, devm allocation, syscon/regmap helpers.
- Static compatible tables for AM654, AM64, and AM62 variants.

## Integration points
- Compatible strings include `ti,am654-ehrpwm-tbclk`, `ti,am64-epwm-tbclk`, `ti,am62-epwm-tbclk`, and `ti,am62-audio-refclk`.
- Used for low-complexity gate clocks whose control lives in a syscon block rather than a dedicated clock controller.
- Exports clocks via `devm_of_clk_add_hw_provider()`.

## Risks
- The driver assumes every gate is a simple set/clear bit with no handshake or delay requirements; it is unsuitable for more complex clock-control blocks.
- Clock naming changes when a parent exists (`<name>:<parent>`), which can surprise users expecting fixed names.
- Failed registration of one entry only emits a warning and continues, so partial providers are possible.

## Test/build signals
- Build signal is clean compilation with regmap/syscon support.
- Runtime signal is successful provider registration and correct gate-bit behavior for PWM timebase and audio reference clocks.
- Parent-requiring compatibles should be tested with and without a parent to confirm the intended validation path.
