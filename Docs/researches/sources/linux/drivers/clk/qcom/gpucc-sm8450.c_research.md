# Research: sources/linux/drivers/clk/qcom/gpucc-sm8450.c

## Purpose
This driver provides the GPU clock controller for SM8450 and the closely related SM8475. It exposes dual PLLs, a large hub/GMU/GX clock tree, reset lines, and CX/GX GDSCs, with probe-time variant logic to swap PLL register layouts and programming sequences.

## Important APIs/data structures
- `gpu_cc_pll0` and `gpu_cc_pll1` are declared as Lucid Evo PLLs by default, but probe can switch their `regs` pointers to Lucid OLE register definitions for SM8475.
- Separate static configs exist for the base SoC and the SM8475 variant (`sm8475_gpu_cc_pll0_config`, `sm8475_gpu_cc_pll1_config`).
- `gpu_cc_sm8450_clocks` exports a large set of FF, GMU, hub, XO, demet, memnoc, MND graphics, graphics read-DVM, and PLL clocks.
- `gpu_cc_sm8450_resets` covers XO, GX, CX, GFX3D AON, ACD, FAST_HUB, FF, GMU, and GX ACD iroot resets.
- `gpu_gx_gdsc` includes multiple resets and uses `CLAMP_IO | AON_RESET | SW_RESET | POLL_CFG_GDSCR`.

## Control flow
Static declarations define the full resource model. `gpu_cc_sm8450_probe()` maps registers, then checks whether the node is `qcom,sm8475-gpucc`. For SM8475 it rewrites both PLLs’ `regs` pointers to the Lucid OLE table and programs them with the SM8475-specific configs through `clk_lucid_ole_pll_configure()`. Otherwise it programs the default SM8450 Lucid Evo configs with `clk_lucid_evo_pll_configure()`. After variant-specific PLL setup it registers all clocks, resets, and GDSCs with `qcom_cc_really_probe()`.

## Dependencies
- Linux clock-provider, platform, module, and regmap APIs.
- Qualcomm Lucid Evo and Lucid OLE PLL support plus branch, RCG, divider, mux, PHY mux, GDSC, reset, and common CC helpers.
- Device-tree clock and reset bindings for SM8450 GPUCC.

## Integration points
- Device tree may bind either `qcom,sm8450-gpucc` or `qcom,sm8475-gpucc`; compatibility affects both PLL register layout and configuration values.
- Consumers integrate with a very broad clock/reset surface, including demet and graphics RDVM paths.
- Power management integrates with CX/GX GDSCs, especially the reset-heavy GX domain.
- Variant behavior is encoded through probe-time mutation rather than separate descriptors.

## Risks
- Probe mutates shared static PLL state (`regs` pointers) based on compatibility, which assumes only one homogeneous instance exists.
- The driver’s variant logic changes both PLL type and configuration data; a partial update would be catastrophic.
- The large number of exported branches makes it easy for unused but hardware-important clocks to regress.
- No runtime PM path is present despite the complexity of the block.

## Test/build signals
- Build signal: the module description explicitly names both SM8450 and SM8475.
- Runtime signal: correct bring-up requires the right compatibility branch, successful dual-PLL programming, and descriptor registration.
- Because the variant logic mutates live objects, testing both compatibles is especially important after refactors.
