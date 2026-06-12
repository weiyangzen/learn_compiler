# Research: sources/linux/drivers/clk/rockchip/clk-gate-grf.c

## Purpose

This file implements Rockchip gate clocks that are controlled through GRF-backed regmap bits instead of the usual CRU gate registers. It exists for clocks whose enable semantics require writing a bit in a system register block such as the RK3576 SAI MCLK gates.

## Important APIs/Data Structures

- `struct rockchip_gate_grf` stores the `clk_hw`, target regmap, register offset, bit shift, and gate flag bits.
- `rockchip_gate_grf_enable()` and `rockchip_gate_grf_disable()` update the regmap bit using either normal polarity or `CLK_GATE_SET_TO_DISABLE` inverted polarity rules.
- `rockchip_gate_grf_is_enabled()` uses `regmap_test_bits()` and inverts the result when the gate flag says “set to disable.”
- `rockchip_clk_register_gate_grf()` is the public registration helper.

## Control Flow

- Registration validates that the supplied regmap is not an error pointer, allocates `rockchip_gate_grf`, initializes a one-parent or zero-parent clock, and registers it with CCF.
- Enable computes the desired output value plus an optional hiword write mask bit when `CLK_GATE_HIWORD_MASK` is set, then updates the target register via `regmap_update_bits()`.
- Disable performs the inverse update using the same mask construction.
- Status reads the current bit through `regmap_test_bits()` and normalizes errors to “disabled” by returning zero on negative regmap status.

## Dependencies

- Regmap for register access and field updates.
- Common clock framework for gate callbacks and registration.
- Rockchip-local flag definitions from `clk.h`.

## Integration Points

- SoC-specific Rockchip clock drivers call `rockchip_clk_register_gate_grf()` for gates that live in a GRF or similar syscon-style register region.
- Parent wiring is simple: the helper exposes either one explicit parent or no parent depending on the caller’s arguments.
- The implementation is parallel to standard CCF gate clocks but uses regmap instead of raw MMIO, which makes it suitable for shared system-controller register blocks.

## Risks

- Status handling converts regmap read failures into “disabled,” which is pragmatic for the CCF API but can hide bus or syscon integration faults.
- Correct behavior depends on the caller providing the right polarity flags. A wrong `CLK_GATE_SET_TO_DISABLE` setting inverts enable semantics completely.
- Hiword-mask handling is encoded manually; a wrong register description can either fail to update the intended bit or clobber adjacent state.

## Test/Build Signals

- Build signal: this file depends on regmap support and is linked into the common Rockchip clock object.
- Registration signal: passing an unavailable regmap causes an immediate `-EOPNOTSUPP`.
- Runtime signal: enable and disable should produce observable bit flips in the GRF register space, with `is_enabled()` reflecting the configured polarity.
- Integration signal: platforms using GRF-gated clocks should be able to mix this helper with the rest of the Rockchip clock tree without special parent-handling logic.
