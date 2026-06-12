# Research: sources/linux/drivers/clk/mediatek/clk-mt6735-infracfg.c

## Purpose
This driver implements the MT6735 infracfg clock and reset domain. It exposes infrastructure bus/peripheral gates and a reset-controller mapping for a set of always-on and shared SoC infrastructure blocks.

## Important APIs/Data Structures
Important data includes `infra_cg_regs`, `infracfg_gates[]`, `infracfg_rst_bank_ofs`, `infracfg_rst_idx_map`, `infracfg_resets`, and `infracfg_clks`. One gate, `apxgpt`, is flagged `CLK_IS_CRITICAL`, which is a meaningful behavioral annotation in the table.

## Control Flow
There is no custom probe code; `mtk_clk_simple_probe()` registers both clocks and resets based on the `infracfg_clks` descriptor matched by `mediatek,mt6735-infracfg`. The reset side relies on a nontrivial index map that translates binding IDs into bit positions within the reset bank.

## Dependencies
The file depends on shared gate and reset helpers, MT6735 infra clock/reset dt-bindings, and upstream parents such as `axi_sel`, `aud_intbus_sel`, and `pmicspi_sel` defined by the MT6735 top clock driver.

## Integration Points
This node is both a clock provider and a reset provider for infrastructure clients. Non-clock drivers that need to reset GCE, M4U, CLDMA, PMIC wrap, or related blocks integrate through the reset map published here.

## Risks
The reset index map is the main subtlety: a wrong entry would create a valid build but reset the wrong hardware block at runtime. Gate metadata errors can also be amplified because infrastructure clocks are widely shared and often required early.

## Test/Build Signals
Expected signals are successful registration of both onecell clocks and reset-controller functionality. Runtime confirmation comes from infra clients probing cleanly and reset consumers observing correct line-to-bit mapping.
