# Research: sources/linux/drivers/clk/xilinx/clk-xlnx-clock-wizard.c

## Purpose
This file implements the Xilinx Clocking Wizard IP driver, exposing one or more programmable output clocks and handling both classic and Versal-specific dynamic reconfiguration flows.

## Important APIs/Data Structures
- `struct clk_wzrd` owns the MMIO base, input clocks, optional notifier state, suspend state, internal clocks, and output provider array.
- `struct clk_wzrd_divider` stores per-clock register location, bitfield info, cached divisor components, and a shared lock.
- Multiple `clk_ops` tables cover read-only dividers, fractional output 0, single-output dynamic reconfiguration, and full reconfiguration of multiplier/divider chains for classic and Versal hardware.
- `clk_wzrd_get_divisors()` and `clk_wzrd_get_divisors_ver()` search legal multiplier/divider combinations under VCO constraints.
- `clk_wzrd_register_output_clocks()` constructs the exported clock topology and internal helper clocks.
- `clk_wzrd_probe()` validates DT properties, maps registers, enables the AXI clock, registers outputs, and installs notifiers when speed-grade limits are provided.

## Control Flow
- Probe reads `xlnx,nr-outputs`, maps the resource, enables `s_axi_aclk`, and, unless `xlnx,static-config` is present, acquires `clk_in1` and registers output clocks.
- For one-output designs it registers a direct programmable divider from `clk_in1`.
- For multi-output designs it creates internal multiply and divide helper clocks, then per-output divider clocks; output 0 on non-Versal hardware gets a fractional-capable implementation.
- Dynamic reconfiguration code writes divider/multiplier fields, polls the DR lock status register, triggers reconfiguration, and polls again.
- Optional clock notifiers reject parent-rate changes that would exceed Wizard input or AXI clock limits.

## Dependencies
- Depends on OF, MMIO, polling helpers, common clock framework internals, and device PM support.

## Integration Points
- Exports an OF one-cell hardware clock provider for `xlnx,clocking-wizard*` and `xlnx,versal-clk-wizard`.
- Consumes `clk_in1` and `s_axi_aclk` from parent clock providers.

## Risks
- The rate-search and reconfiguration logic is complex and highly hardware-specific; subtle arithmetic mistakes can yield unstable or unlocked outputs.
- Some code paths reuse bitfield macros in dense ways, making maintenance error-prone.
- Reconfiguration depends on lock polling and fixed timeouts; marginal hardware or clock inputs may hit timeout failures.

## Test/Build Signals
- Build success requires `CONFIG_COMMON_CLK_XLNX_CLKWZRD`.
- Runtime signals are successful probe, accurate rate rounding, and successful DR lock polling during dynamic rate changes.
