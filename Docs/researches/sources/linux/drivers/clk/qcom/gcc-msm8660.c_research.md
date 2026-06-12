# Research: sources/linux/drivers/clk/qcom/gcc-msm8660.c

## Purpose

`gcc-msm8660.c` implements the Qualcomm GCC driver for the older MSM8660 platform. Its job is to describe the SoC-wide clock and reset block in Common Clock Framework terms, with emphasis on GSBI serial engines, SDC controllers, USB, TSIF, PRNG, PMIC arbitration, EBI/ADM fabric clocks, and a large reset controller surface. Compared with newer GCC drivers, this file is narrower in abstraction: it exposes clocks and resets, but it does not register GDSCs or extra driver data.

## Important APIs and Data Structures

- `struct clk_pll pll8` models the primary programmable PLL in this file. It uses legacy PLL registers (`l_reg`, `m_reg`, `n_reg`, `config_reg`, `mode_reg`, `status_reg`) and `clk_pll_ops`, reflecting the older clock hardware block generation.
- `struct clk_regmap pll8_vote` wraps `pll8` in a voteable gate using `clk_pll_vote_ops`. This is important because most programmable peripheral sources use the voteable PLL object as parent rather than the raw PLL directly.
- Parent selection is driven by `gcc_pxo_pll8_map`, `gcc_pxo_pll8_cxo_map`, and their companion `clk_parent_data` arrays. These map board-supplied `pxo` and `cxo` inputs plus the locally registered `pll8_vote` clock into legacy source select fields.
- `struct freq_tbl` tables are reused heavily:
  - `clk_tbl_gsbi_uart` drives all GSBI UART source clocks.
  - `clk_tbl_gsbi_qup` drives all GSBI QUP source clocks.
  - `clk_tbl_gp`, `clk_tbl_sdc`, `clk_tbl_tsif_ref`, and `clk_tbl_usb` define the remaining source rates for general-purpose clocks, SD controllers, TSIF reference, and USB transceiver/reference paths.
- `struct clk_rcg` is the core programmable source type in this driver. Each GSBI UART/QUP source, GP source, SDC source, TSIF ref source, and USB source uses explicit `ns_reg` and `md_reg` programming with MN counters, pre-dividers, and source selectors.
- `struct clk_branch` wraps each source into a consumer-facing gate or exposes simple fabric/interface clocks. The file uses both ordinary halt checks and `BRANCH_HALT_VOTED` for resources controlled through shared voting logic.
- `struct qcom_reset_map gcc_msm8660_resets[]` is unusually large and covers far more than peripheral block resets: it includes AFAB/SFAB/DFAB fabrics, ADM engines, PMIC arbiters, USB PHYs, GSBI blocks, modem-related resets, subsystem reset lines, and CPU/SCSS resets.
- `struct qcom_cc_desc gcc_msm8660_desc` aggregates the regmap configuration, clock table, and reset table for the common probe path.

## Control Flow

This file also uses a mostly static data-driven model:

1. `pll8` and `pll8_vote` establish the main high-frequency parent that most generated clocks rely on.
2. Parent maps and clock-parent-data arrays tie board-level oscillator names (`pxo`, `cxo`) and the voted PLL into source selectors.
3. Families of nearly identical `clk_rcg` objects are instantiated for GSBI UARTs, GSBI QUP blocks, GP clocks, SDC controllers, TSIF reference, and USB sources. Each family shares a frequency table and per-instance register offsets.
4. Matching `clk_branch` gates expose final clocks to consumers. Many branches set `CLK_SET_RATE_PARENT`, so consumer rate changes flow back into the corresponding source RCG.
5. Additional branch clocks expose interface or bus clocks such as GSBI H-clocks, USB H-clocks, SDC H-clocks, EBI2, ADM, modem AHB, PMIC arbitration, and RPM message RAM.
6. Near the end of the file, the `gcc_msm8660_clks[]` array maps DT binding indices to registered clock objects, while `gcc_msm8660_resets[]` maps reset IDs to offsets and bits.
7. `gcc_msm8660_probe()` delegates registration entirely to `qcom_cc_probe(pdev, &gcc_msm8660_desc)`.
8. The driver is registered via `core_initcall(gcc_msm8660_init)`, making it available early in boot.

The imperative execution path is therefore short, but the static definition graph is repetitive and sensitive to register/ID alignment.

## Dependencies

- Linux CCF and platform driver infrastructure: `linux/clk-provider.h`, `linux/platform_device.h`, `linux/module.h`, `linux/of.h`, and `linux/regmap.h`.
- Local Qualcomm clock helper layers: `common.h`, `clk-regmap.h`, `clk-pll.h`, `clk-rcg.h`, `clk-branch.h`, and `reset.h`.
- Device tree bindings:
  - `dt-bindings/clock/qcom,gcc-msm8660.h` for exported clock IDs.
  - `dt-bindings/reset/qcom,gcc-msm8660.h` for exported reset IDs.
- Board-level firmware clock names matter on this platform. The parent-data arrays refer to `pxo`/`pxo_board` and `cxo`/`cxo_board`, so integration depends on those firmware clock providers existing under the expected names.
- Regmap access is constrained by `gcc_msm8660_regmap_config`, which defines a 32-bit register map with maximum register `0x363c`.

## Integration Points

- Device tree compatibility is `"qcom,gcc-msm8660"`.
- Downstream consumers request clocks through the exported IDs backed by `gcc_msm8660_clks[]`. The main visible consumer groups in this file are GSBI serial blocks, SD controllers, USB blocks, TSIF, PMIC SSBI, PRNG, and various bus/interface clocks.
- Reset-controller integration is extensive. The file exposes low-level subsystem and fabric resets in addition to peripheral resets, so code outside the GCC driver can coordinate modem, memory, bus, and CPU-related reset operations through standard reset APIs.
- Most generated peripheral clocks use the voted PLL (`pll8_vote`) as parent, so integration with shared vote semantics is central to the design.
- Because many branches set `CLK_SET_RATE_PARENT`, device drivers using UART, QUP, SDC, USB, or TSIF clocks can indirectly reprogram the underlying RCGs when they ask for different rates.

## Risks

- The file is structurally repetitive. Each GSBI and SDC instance differs mostly by register offsets and halt bits, which makes copy/paste mistakes a real maintenance risk.
- The clock source programming model is legacy and register-dense. Errors in `mn` fields, divider widths, or selector maps would likely compile cleanly but produce incorrect rates.
- The large reset map covers critical SoC infrastructure, not just leaf peripherals. A bad offset or bit assignment could reset the wrong fabric or subsystem.
- Parent naming is externally sensitive. If `pxo`/`cxo` firmware names change or are absent on a board, probe or later rate selection may fail even though the local clock graph is otherwise correct.
- `core_initcall` means this driver participates in early boot ordering. Regressions can surface as dependent-driver probe failures far away from the GCC code itself.
- There is no local protection against drift between DT binding IDs and the `gcc_msm8660_clks[]` / `gcc_msm8660_resets[]` array order.

## Test and Build Signals

- Build signal: this file compiles as a classic Qualcomm GCC platform driver with both clock and reset bindings required. Its successful build implies the legacy PLL, RCG, branch, and common GCC helper APIs are available in the tree.
- Initialization signal: `core_initcall(gcc_msm8660_init)` indicates the driver is expected to register before many ordinary platform devices probe.
- Probe signal: like the other GCC drivers, `gcc_msm8660_probe()` is only a thin wrapper around `qcom_cc_probe()`. Failures are therefore most likely descriptor/regmap/integration problems rather than local imperative bugs.
- Runtime signals are peripheral-centric: GSBI UART/QUP operation, SDC card clocks, TSIF reference generation, USB transceiver/system clocks, PRNG clock enablement, PMIC SSBI access, and reset-controller behavior all depend on correct registration from this file.
- The source file contains no unit tests, diagnostics, or self-checking logic. Practical validation comes from successful early probe and correct bring-up of the peripherals and reset lines represented in the tables.
