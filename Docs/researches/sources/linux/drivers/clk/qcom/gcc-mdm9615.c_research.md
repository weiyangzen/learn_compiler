# Research: sources/linux/drivers/clk/qcom/gcc-mdm9615.c

## Purpose
This file implements the Qualcomm GCC driver for MDM9615. It is an older-style GCC driver centered on classic PLLs, `clk_rcg` roots, and `clk_branch` gates. It provides clocks and resets for GSBI UART/QUP blocks, general-purpose clocks, PRNG, SDC1/SDC2, USB HS1 and USB HSIC, crypto-engine support clocks, DMA BAM, PMIC arbitration, EBI2, and several always-needed bus interface clocks.

## Important APIs and Data Structures
- `struct clk_pll` plus `struct clk_regmap` vote wrappers define `pll0`, `pll8`, and `pll14`, while `pll4_vote` references an externally provided PLL4 input through DT.
- Parent maps such as `gcc_cxo_map`, `gcc_cxo_pll8_map`, and `gcc_cxo_pll14_map` encode the limited parent selection model used by this SoC: CXO board clock, PLL8, and PLL14.
- `struct clk_rcg` is the main programmable source primitive in this file. Unlike newer `clk_rcg2` users, these roots explicitly describe `ns_reg`, `md_reg`, M/N counters, pre-dividers, and source select fields.
- Shared frequency tables define the legal rates for GSBI UART, GSBI QUP, GP clocks, SDC, USB HS1 system, USB HSIC system, and USB HSIC HSIC clocks.
- `struct clk_branch` models the leaf gates and many interface clocks. The file uses halt bits and, in some cases, HWCG bits to describe how each branch should be controlled or observed.
- `struct qcom_reset_map gcc_mdm9615_resets[]` publishes resets for DMA BAM, CE1, both SDCs, ADM0 pieces, USB HS1/HSIC, GSBI1-5, and PDM.
- `struct qcom_cc_desc gcc_mdm9615_desc` is the final descriptor handed to the Qualcomm common registration helper.

## Control Flow
The file is organized as a hand-written clock database:
- PLL definitions come first.
- Parent maps and root frequency tables follow.
- Each functional area then declares its `clk_rcg` source and matching `clk_branch` leaf, for example GSBI UART/QUP pairs, GP clock pairs, SDC pairs, and USB source/leaf pairs.
- A final clock pointer table exposes every exportable object through the DT binding namespace.
- The reset map and regmap configuration complete the registration metadata.

Runtime registration is straightforward:
- `gcc_mdm9615_init()` registers the platform driver using `core_initcall`.
- The driver matches `"qcom,gcc-mdm9615"`.
- `gcc_mdm9615_probe()` maps the register block with `qcom_cc_map()` and, if successful, finishes registration with `qcom_cc_really_probe(&pdev->dev, &gcc_mdm9615_desc, regmap)`.

The main topology pattern is PLL/CXO parent -> `clk_rcg` rate generation -> `clk_branch` gate. Examples include:
- GSBI UART roots fed from PLL8 for standard serial baud-related rates.
- GSBI QUP roots fed from CXO or PLL8 for I2C/SPI-style rates.
- USB HSIC HSIC root fed from PLL14, while other USB paths use CXO/PLL8.
- GP clocks using CXO-only roots, which keeps those outputs simple and low risk.

## Dependencies
- Linux platform, module, OF, regmap, and common clock framework headers.
- Qualcomm helper headers `common.h`, `clk-regmap.h`, `clk-pll.h`, `clk-rcg.h`, `clk-branch.h`, and `reset.h`.
- Device-tree clock IDs from `dt-bindings/clock/qcom,gcc-mdm9615.h`.
- Device-tree reset IDs from `dt-bindings/reset/qcom,gcc-mdm9615.h`.
- External inputs `cxo_board` and DT-provided `pll4`.
- Qualcomm common registration helpers `qcom_cc_map()` and `qcom_cc_really_probe()`.

## Integration Points
- Serial integration is large: GSBI1-5 each expose both UART and QUP source/leaf clocks, plus separate GSBI HCLK branches.
- Storage integration is through `sdc1_*` and `sdc2_*` roots, leaves, and resets.
- USB integration is split into several distinct functions: HS1 transceiver/system clocks, HSIC transceiver/system/HSIC clocks, calibration clock, and bus interface clocks.
- Platform management integration appears through PMIC arbiter clocks, RPM message RAM, ADM0, DMA BAM, CE1, and EBI2 branches.
- The exported clock array is the contract surface used by DT consumers; the reset map is the parallel integration surface for peripheral reset control.

## Risks
- This is an older, field-heavy `clk_rcg` driver. The manual `ns_reg`/`md_reg`/M/N/pre-div/source` programming model is easy to misconfigure and harder to reason about than newer helper abstractions.
- Several frequency tables encode precise fractional divisors for UART, SD, and USB paths. Small mistakes here would surface as protocol instability rather than an obvious registration failure.
- `pll4_vote` depends on an external DT parent rather than an in-file PLL definition, so integration correctness depends on the surrounding clock topology being described accurately.
- Many branches expose only halt bits or HWCG metadata, with no extra safety logic. If a halt bit definition is wrong, enable/disable behavior can look successful in software while hardware state diverges.
- Because the file bundles many unrelated peripheral clocks into one controller, regressions in shared parents like PLL8 can affect serial, storage, and USB simultaneously.

## Test/Build Signals
- The file has standard kernel driver metadata, including a module alias and DT match table for `"qcom,gcc-mdm9615"`.
- `core_initcall` again indicates boot-time registration is expected.
- There is no explicit test code or post-registration sanity check. The best signals are successful probe, visible clock exports, and correct runtime behavior of GSBI, SDC, and USB consumers that depend on the encoded rate tables.
- The presence of both clock and reset DT bindings is a build/integration signal that this file is intended to be consumed as a combined clock-controller and reset-controller provider.
