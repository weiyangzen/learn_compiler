# Research: sources/linux/drivers/clk/xilinx/xlnx_vcu.c

## Purpose
This file initializes the Xilinx VCU logicore block, handles isolation/reset sequencing, models the VCU PLL, and exports VCU encoder/decoder leaf clocks.

## Important APIs/Data Structures
- `struct xvcu_device` stores device pointers, register mappings, acquired parent clocks, optional reset GPIO, PLL handles, and one-cell provider state.
- `struct xvcu_pll_cfg` table maps legal feedback-divider values to the analog PLL configuration fields.
- `struct vcu_pll` stores the PLL register base and VCO limits.
- `xvcu_pll_*()` implement PLL rate determination, rate programming, enable, disable, and lock polling.
- `xvcu_clk_hw_register_leaf()` builds a mux -> divider -> gate chain for each leaf clock control register.
- `xvcu_register_clock_provider()` creates the PLL, a mandatory fixed-factor post-divider, and four leaf clocks.

## Control Flow
- Probe maps `vcu_slcr`, locates the logicore settings regmap either by compatible lookup or direct MMIO, then acquires and enables `aclk` plus `pll_ref`.
- It optionally toggles a reset GPIO to remove VCU isolation, writes the gasket-init register, and registers the clock provider.
- The provider exports `venc_core_clk`, `venc_mcu_clk`, `vdec_core_clk`, and `vdec_mcu_clk` plus the underlying PLL chain.
- Remove reverses the process by unregistering clocks, reasserting isolation/reset, clearing the gasket register, and disabling `aclk`.

## Dependencies
- Depends on regmap, GPIO consumer API, common clock framework, Xilinx VCU syscon definitions, and DT binding clock IDs.

## Integration Points
- Provides a clock source and initialization path for VCU encoder/decoder hardware blocks.
- Consumes `aclk` and `pll_ref` from the surrounding clock tree and optionally a `reset` GPIO from DT.

## Risks
- `xvcu_register_pll_post()` requires the PLL output divider to already be `1`, otherwise provider registration fails.
- The PLL feedback divider is clamped to a limited range and only supported values present in `xvcu_pll_cfg[]` are accepted.
- Cleanup is asymmetric: `xvcu_unregister_clock_provider()` unregisters leaf and fixed-factor clocks but relies on devm for the programmable PLL.

## Test/Build Signals
- Build success requires `CONFIG_XILINX_VCU`.
- Runtime signals are successful isolation removal, provider registration, PLL lock acquisition, and valid leaf clock operation.
