# Research: sources/linux/drivers/clk/qcom/ecpricc-qdu1000.c

## Purpose
This driver implements the Qualcomm ECPRI clock controller for the QDU1000 platform. It models the eCPRI subsystem clock tree, programs two local Lucid Evo PLLs, exposes a large set of Ethernet/eCPRI/PHY clocks to consumers, and publishes a small reset controller for the eCPRI wrapper blocks.

## Important APIs/Data Structures
- `ecpri_cc_pll0` and `ecpri_cc_pll1` are `struct clk_alpha_pll` instances backed by `ecpri_cc_pll0_config` and `ecpri_cc_pll1_config`; they provide fixed 700 MHz and 806 MHz local sources.
- `ecpri_cc_parent_map_{0,1,2}` plus matching `ecpri_cc_parent_data_*` arrays define how local mux selectors map to external GCC sources and the two local PLL outputs.
- `struct clk_rcg2` objects such as `ecpri_cc_ecpri_clk_src`, `ecpri_cc_ecpri_dma_clk_src`, and the many `ecpri_cc_eth_100g_*_clk_src` entries represent the programmable root generators for subsystem domains.
- `struct clk_regmap_div` objects expose read-only divider taps used to derive lane-specific HM/FF clocks from shared parents.
- `struct clk_branch` and `struct clk_mem_branch` instances gate the exported functional clocks, with `clk_branch2_ops` or `clk_branch2_mem_ops` depending on whether memory-core aware halt handling is required.
- `ecpri_cc_qdu1000_clocks[]` is the exported clock inventory. It spans core eCPRI clocks, DMA/NOC clocks, multiple 100G Ethernet front-haul and C2C clocks, MACSEC clocks, MSS clocks, and per-lane RX/TX PHY clocks for five PHY blocks.
- `ecpri_cc_qdu1000_resets[]` provides reset lines for the eCPRI SS, C2C, FH0/FH1/FH2, ETH wrapper, modem, and NOC blocks.
- `ecpri_cc_qdu1000_desc` packages the regmap, clock table, and reset table for the Qualcomm common clock registration helpers.

## Control Flow
Probe is the only dynamic path in this file. `ecpri_cc_qdu1000_probe()` first maps the MMIO region through `qcom_cc_map()`. If mapping succeeds, it explicitly programs both local PLLs with `clk_lucid_evo_pll_configure()`, so the driver does not rely on boot firmware to leave those PLLs in a usable state. It then hands the fully described topology to `qcom_cc_really_probe()`, which registers the clocks and reset controller with the common clock framework.

The rest of the file is a static description of the hardware graph. Parent maps connect mux selectors to either board TCXO, upstream GCC GPLLs, or the local ECPRI PLLs. Frequency tables define legal operating points for each root clock generator. Dividers and branch clocks then fan those roots out into transport-specific outputs such as UDP FIFO clocks, HM/FF lane clocks, MAC reference clocks, MACSEC clocks, MSS clocks, and direct PHY lane clocks. Consumers receive the final branch clocks through the exported indices in the dt-binding header.

## Dependencies
- Linux common clock framework, regmap, platform driver, and module infrastructure.
- Qualcomm clock helpers from `clk-alpha-pll.h`, `clk-branch.h`, `clk-rcg.h`, `clk-regmap-divider.h`, `clk-regmap-mux.h`, `common.h`, and `reset.h`.
- Device-tree bindings from `dt-bindings/clock/qcom,qdu1000-ecpricc.h`.
- External parent clocks supplied by the board DT, including `bi_tcxo` and several GCC eCPRI GPLL outputs.
- Qualcomm CC probe helpers `qcom_cc_map()` and `qcom_cc_really_probe()`.

## Integration Points
- The compatible string is `qcom,qdu1000-ecpricc`, so DT is the binding point for instantiation.
- The driver sits below eCPRI, Ethernet, modem/MSS, NOC, and PHY consumers that request clock IDs from `qcom,qdu1000-ecpricc.h`.
- It depends on a separate GCC provider to supply the `DT_GCC_ECPRI_CC_GPLL*` parent inputs referenced by the parent-data arrays.
- Reset consumers use the same provider instance for block-level resets such as eCPRI SS and front-haul wrappers.
- The exported lane clocks indicate integration with SerDes or PHY drivers that need fixed RX/TX gate points rather than programmable rates.

## Risks
- The file is almost entirely static topology data, so correctness depends on register offsets, mux selector values, and frequency table entries being exact; a single mismatch can misclock a transport block without obvious compile-time failure.
- Probe always reprograms both local PLLs. That is intentional, but it assumes no earlier firmware/user has configured those PLLs to a different required rate.
- Many exported clocks are replicated patterns across FH/C2C/lane instances. That repetition increases the chance of copy/paste mistakes in register offsets, parent maps, or output IDs.
- Several branch clocks use memory-aware branch ops, which implies some consumers are sensitive to force-memory-core semantics; misclassification there could cause halt polling problems or low-power instability.
- There is no per-clock runtime policy in the file beyond legal tables and gate wiring, so validation depends heavily on integration testing with actual consumers.

## Test/Build Signals
- Build-time inclusion is controlled by the Qualcomm clock driver configuration that compiles this source into the kernel clock subsystem.
- Successful probe requires the DT node, MMIO region, and all named parent clocks to exist and be registerable.
- `clk_lucid_evo_pll_configure()` executing during probe is a strong functional signal that the driver owns PLL bring-up rather than only registering preconfigured clocks.
- No dedicated self-tests exist in the file. Practical validation signals are successful clock registration, correct rate switching for the defined RCGs, and working reset/clock behavior in eCPRI and Ethernet consumers.
