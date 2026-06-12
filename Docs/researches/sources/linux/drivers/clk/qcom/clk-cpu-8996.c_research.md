# Research: sources/linux/drivers/clk/qcom/clk-cpu-8996.c

## Purpose
- Implements the MSM8996 APCC CPU clock driver for both power and performance clusters.
- Models a multi-leg CPU clock tree with primary PLLs, alternate PLLs, PLL/2 paths, ACD paths, SMUX/PMUX muxing, notifier-driven safe switching, and ACD initialization.

## Important APIs/Data Structures
- Static `clk_alpha_pll` instances describe primary and alternate PLLs for `pwrcl` and `perfcl`.
- `pwrcl_smux` and `perfcl_smux` use `clk_regmap_mux_closest_ops` for the secondary mux between XO, PLL/2, and auxiliary source.
- `struct clk_cpu_8996_pmux` wraps the primary mux plus a rate-change notifier; its ops decide between SMUX and ACD legs around `DIV_2_THRESHOLD`.
- `qcom_cpu_clk_msm8996_register_clks()` performs the core hardware bring-up and CCF registration.
- `qcom_cpu_clk_msm8996_acd_init()` programs Kryo L2 ACD registers and selects the local cluster’s ACD control path.

## Control Flow
- Probe allocates a onecell clock provider for two outputs, maps MMIO, creates the regmap, then calls the shared registration routine.
- Registration first parks both clusters on a safe GPLL0-derived 300 MHz source, programs auto-clock-selection defaults, configures four PLLs, waits for lock, enables auto clock selection, initializes ACD, programs pulse swallower settings, and finally switches both clusters onto the ACD leg.
- Fixed-factor clocks for PLL/2 and ACD legs are registered first, then the regmap-backed PLLs, SMUXes, and PMUXes.
- Alternate PLLs are explicitly prepared/enabled so rate transitions can temporarily move the CPU away from the primary PLL being reprogrammed.
- The PMUX notifier re-initializes ACD and temporarily switches to the SMUX path when a frequency drop crosses the `/2` threshold, preventing transient overvolting while parent rates are updated top-down by the CCF.

## Dependencies
- Uses alpha PLL support, regmap clock helpers, and generic regmap mux helpers from sibling files.
- Depends on Kryo L2 accessor APIs, CPUID access, OF/platform/regmap infrastructure, and Linux CCF notifier support.
- Assumes parent clocks named `xo` and `sys_apcs_aux` are available from firmware/device tree.

## Integration Points
- Exposes two CPU clocks through an OF onecell provider: one for the power cluster and one for the performance cluster.
- Integrates tightly with the shared alpha PLL framework and with hardware ACD logic that sits outside a normal register-only clock block.
- The PMUX and SMUX abstractions mirror the hardware topology documented in the file header and are the clocks other kernel subsystems will manipulate through standard CCF APIs.

## Risks
- The topology is timing-sensitive: safe-source parking, auto-clock-select programming, and alt-PLL bring-up all need to happen before consumers start requesting rate changes.
- Static singleton clock objects and cached notifier state mean the driver assumes a single APCC instance.
- ACD initialization depends on the executing CPU cluster and low-level Kryo register access; incorrect affinity handling would program only one side correctly.
- Several `clk_prepare_enable()` and notifier-registration calls do not deeply validate recovery paths, so partial probe failure could leave clocks configured but not fully represented.

## Test/Build Signals
- Build signals include the OF match table for `qcom,msm8996-apcc`, successful linkage against Kryo accessors, and module-platform-driver registration.
- Runtime validation comes from stable CPU frequency transitions above and below `600 MHz`, working OF clock provider registration, and absence of ACD or PLL lock warnings.
- There are no unit tests; this driver is validated through bring-up on MSM8996 systems and correct cpufreq behavior.
