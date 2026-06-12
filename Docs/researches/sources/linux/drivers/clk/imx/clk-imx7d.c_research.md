# Research: sources/linux/drivers/clk/imx/clk-imx7d.c

## Purpose
Implements the i.MX7D CCM clock-tree bring-up path. The file builds the full SoC clock graph from Anatop PLLs and PFDs through CCM root muxes, dividers, and gates, then publishes that graph through a onecell OF clock provider.

## Important APIs/Data Structures
- `static struct clk_hw_onecell_data *clk_hw_data` and `static struct clk_hw **hws`: central registry used to allocate and publish all `IMX7D_CLK_*` hardware clocks.
- Parent-selection tables such as `arm_a7_sel`, `nand_sel`, `enet*_sel`, and `lvds1_sel`: declarative mux input maps for each root clock.
- Shared gate reference counters `share_count_sai*`, `share_count_nand`, `share_count_enet*`: coordinate multi-consumer gate bits for SAI, NAND/USDHC, and ENET clock groups.
- Divider tables `test_div_table` and `post_div_table`: encode non-linear divider values used by PLL test/post-divider blocks.
- Registration helpers such as `imx_clk_hw_pllv3`, `imx_clk_hw_pfd`, `imx_clk_hw_mux2_flags`, `imx_clk_hw_gate2_shared2`, `imx_clk_hw_divider2`, and `imx_clk_hw_cpu`: the file is mostly a large declarative assembly of these helper calls.

## Control Flow
- `imx7d_clocks_init()` allocates `clk_hw_data`, seeds always-present inputs (`dummy`, `osc`, `ckil`), and maps the Anatop node.
- It registers PLL source muxes, PLL blocks, bypass muxes, gates, test/post dividers, PFD outputs, and fixed-factor derivatives first, so downstream roots can reference stable parent names.
- It then maps the CCM registers and registers root source muxes for CPUs, buses, memory, multimedia, storage, serial, timer, and debug domains.
- For each root domain, the file follows a repeated pipeline: source mux -> gate/control stage -> pre-divider -> post-divider -> final gate exposed as the usable root clock.
- Several peripherals use shared gate helpers so one hardware gate bit services both bus and functional clocks without disabling the block too early.
- The function finishes by creating the CPU clock wrapper, validating the table, registering the OF provider, forcing sane default parents for PLL bypass and selected roots, synthesizing USB fixed-factor clocks, and registering UART aliases.

## Dependencies
- Relies on DT clock IDs from `dt-bindings/clock/imx7d-clock.h`.
- Uses OF node lookup and MMIO mapping (`of_find_compatible_node`, `of_iomap`) for both the Anatop and CCM register banks.
- Depends heavily on i.MX-local clock helper implementations declared through `"clk.h"` and the common clock framework interfaces from `<linux/clk-provider.h>`.

## Integration Points
- Exposes the full i.MX7D clock provider via `CLK_OF_DECLARE(imx7d, "fsl,imx7d-ccm", imx7d_clocks_init)`.
- Bridges to the Anatop provider by looking up the `"fsl,imx7d-anatop"` node and building PLL/PFD clocks before the CCM roots.
- Sets parent relationships that downstream Linux drivers implicitly depend on, including GPT and MIPI CSI defaults.
- Calls `imx_register_uart_clocks()` so serial drivers can consume the expected UART clock names.

## Risks
- The file hard-codes hundreds of register offsets and parent-name strings; a single mismatch can silently route a peripheral onto the wrong source or divider.
- Shared gate counters are correctness-critical: if a root/IPG pair is not assigned the same counter, one client could disable clocks still needed by another.
- Several clocks are marked critical or parent-enabled; changing those flags risks boot failures, DRAM instability, or fabric deadlocks.
- Default parent changes near the end of initialization are observable side effects, so reordering initialization can change runtime frequencies even if registration succeeds.

## Test/Build Signals
- Build health depends on the large `IMX7D_CLK_*` index space matching the populated `hws[]` table; `imx_check_clk_hws()` is the local consistency signal.
- Probe-time failures show up through `WARN_ON(!base)` on missing MMIO mappings or through missing provider registration if `of_clk_add_hw_provider()` is not reached.
- Functional validation signals are downstream: UART clock registration, stable CPU clock creation, correct ENET/SAI shared-gate behavior, and expected root-parent defaults after boot.
