# Research: sources/linux/drivers/clk/renesas/clk-mstp.c

## Purpose
This file implements the generic Renesas MSTP gate-clock framework. It registers module-stop clocks from DT, handles enable/disable polling semantics, and also exposes a generic PM domain attachment path for devices that use MSTP clocks.

## Important APIs/Data Structures
- `struct mstp_clock_group` bundles one SMSTPCR/MSTPSR register pair, a lock, width mode, and an exported `clk_onecell_data`.
- `struct mstp_clock` represents one gated clock bit.
- `cpg_mstp_clock_ops` implements enable/disable/status via register writes and optional status polling.
- `cpg_mstp_attach_dev()` and `cpg_mstp_detach_dev()` integrate MSTP clocks with PM domains using `pm_clk_*`.
- `cpg_mstp_add_clk_domain()` and `cpg_mstp_pd_init_provider()` publish a simple always-on generic PM domain.

## Control Flow
`cpg_mstp_clocks_init()` runs from `CLK_OF_DECLARE`, maps control/status registers, iterates DT clock names and indices, registers each MSTP gate, and publishes an OF clock provider. Separately, SoC CPG drivers call `cpg_mstp_add_clk_domain()` so a later `postcore_initcall()` can publish a PM domain provider. Devices attached to that domain get their MSTP clock added to PM runtime automatically.

## Dependencies
This file depends on common clock framework APIs, OF address parsing, spinlocks, `readl_poll_timeout_atomic()`, PM clock helpers, and genpd APIs.

## Integration Points
It serves DT nodes compatible with `renesas,cpg-mstp-clocks` and is explicitly invoked by older Renesas CPG drivers through `cpg_mstp_add_clk_domain()`. It is also selected by several Renesas SoC Kconfig entries.

## Risks
The implementation assumes a maximum of 32 clocks per group and special-cases some legacy naming/index properties. Polling and 8-bit register width behavior are subtle; mistakes there can leave clocks apparently enabled but actually stopped.

## Test/Build Signals
Build signals are successful compilation with PM/genpd support. Runtime signals are correct gate polling on enable, successful provider publication, and devices acquiring MSTP clocks automatically through the PM domain attach path.
