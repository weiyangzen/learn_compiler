# Research: sources/linux/drivers/clk/qcom/gpucc-milos.c

## Purpose
This driver registers the Qualcomm GPU clock controller for the Milos SoC. It exposes a dense GPUCC block with one Lucid OLE PLL, multiple root clock generators, branch clocks, reset lines, and a CX power domain so downstream GPU, GMU, hub, and interconnect consumers can request clocks through the common Qualcomm clock controller framework.

## Important APIs/data structures
- `struct clk_alpha_pll gpu_cc_pll0` models the primary Lucid OLE PLL and is exported through `gpu_cc_milos_plls`.
- `struct clk_rcg2` instances such as `gpu_cc_ff_clk_src`, `gpu_cc_gmu_clk_src`, `gpu_cc_hub_clk_src`, and `gpu_cc_xo_clk_src` define the programmable roots for FF, GMU, hub, and XO-derived paths.
- `struct clk_branch` entries make up the visible leaf clocks, including always-on style hub and GMU branches.
- `struct gdsc gpu_cc_cx_gdsc` represents the CX power domain with `RETAIN_FF_ENABLE | VOTABLE`.
- `gpu_cc_milos_clocks`, `gpu_cc_milos_resets`, `gpu_cc_milos_critical_cbcrs`, `gpu_cc_milos_driver_data`, and `gpu_cc_milos_desc` are the registration tables consumed by the common QCOM CC layer.
- `qcom_cc_probe()` is used instead of a custom probe sequence; the file relies on descriptor metadata such as `use_rpm = true` and `driver_data` to drive setup.

## Control flow
The file is largely declarative: it defines parent enums, PLL configuration, post-divider tables, frequency tables, RCGs, dividers, branch clocks, GDSCs, reset maps, and the descriptor. Probe is minimal. `gpu_cc_milos_probe()` hands `gpu_cc_milos_desc` to `qcom_cc_probe()`, which is expected to map registers, configure listed alpha PLLs, apply critical CBCR handling, enable runtime PM support implied by `use_rpm`, and register clocks, resets, and GDSCs with the kernel clock framework. The module then binds through `module_platform_driver()` to `qcom,milos-gpucc`.

## Dependencies
- Linux clock framework headers such as `clk-provider.h`, `clk-branch.h`, `clk-rcg.h`, `clk-regmap-divider.h`, and PLL support from `clk-alpha-pll.h` and `clk-pll.h`.
- Qualcomm common CC helpers from `common.h`, especially `qcom_cc_probe()` and descriptor/driver-data structures.
- Power-domain and reset support via `gdsc.h` and `reset.h`.
- Device-tree clock IDs from `dt-bindings/clock/qcom,milos-gpucc.h`.

## Integration points
- Device tree must provide a node compatible with `qcom,milos-gpucc` and supply parent clocks in the same order expected by the DT enum.
- Consumers bind against the exported GPUCC clock IDs and reset IDs from the Milos dt-binding header.
- The common CC layer integrates `gpu_cc_milos_driver_data`, including alpha PLL registration and the set of critical CBCR addresses that must be handled specially.
- The single exposed GDSC integrates with the kernel generic power domain framework for CX GPU power management.

## Risks
- The driver depends heavily on descriptor-driven common code; if `qcom_cc_probe()` semantics change, the lack of explicit local setup may break initialization.
- Critical CBCR addresses are hard-coded. A register layout mismatch would silently keep the wrong clocks enabled or unmanaged.
- `use_rpm = true` means runtime PM expectations are implicit rather than visible in local probe logic; integration issues may surface only on hardware.
- Only one GDSC is modeled here even though the clock tree includes GX-facing branches, so any missing domain description would have to be handled elsewhere.

## Test/build signals
- Build signal: the file is a self-contained platform driver with `MODULE_DESCRIPTION("QTI GPU_CC Milos Driver")` and `MODULE_LICENSE("GPL")`, so successful compilation depends on the Milos dt-binding header and the Qualcomm clock framework symbols.
- Runtime signal: successful binding requires `qcom_cc_probe()` to register the listed clocks, resets, the CX GDSC, and the alpha PLL without local error handling.
- The presence of `gpu_cc_milos_critical_cbcrs` and `driver_data` is a sign that the common probe path is expected to apply SoC-specific safety handling during registration.
