# Research: sources/linux/drivers/clk/renesas/renesas-cpg-mssr.c

## Purpose

This file is the generic Renesas CPG/MSSR implementation used by multiple R-Car and RZ families. It maps SoC-specific static clock descriptions into registered core clocks, module-stop clocks, reset-controller operations, and an always-on PM clock domain exported from the CPG device-tree node.

## Important APIs/Data Structures

- `struct cpg_mssr_priv` is the central runtime object. It owns mapped register bases, the shared `cpg_mssr_pub`, clock arrays, register-layout selectors, saved SMSTPCR state for suspend/resume, reserved clock IDs, and the optional reset-controller instance.
- `struct mstp_clock` wraps each module-stop clock as a `clk_hw` plus packed module index and backpointer to `cpg_mssr_priv`.
- `cpg_mssr_register_core_clk()` interprets `struct cpg_core_clk` entries and creates fixed-rate, fixed-factor, DIV6, or SoC-specific custom clocks.
- `cpg_mssr_register_mod_clk()` creates one CCF clock per `struct mssr_mod_clk`, marks critical or reserved clocks with special flags, and tracks which MSTPCR bits are under Linux control.
- `cpg_mstp_clock_endisable()` is the key hardware gate path. It handles the R-Car, RZ/A, and RZ/T2H register-layout differences, lock protection, post-write delays, and status polling.
- `cpg_mssr_reset_controller_register()` selects either legacy SRCR/SRSTCLR reset operations or RZ/T2H MRCR-style reset operations depending on `reg_layout`.

## Control Flow

- `cpg_mssr_common_init()` runs once per matched CPG node. It performs optional SoC init, allocates the flexible private structure, maps one or two register banks, selects the register-layout tables, initializes the notifier chain, scans reserved DT children, initializes all clock slots to `-ENOENT`, and registers the two-cell OF clock provider.
- `cpg_mssr_early_init()` uses that common state for early boot clock registration, limited to `early_core_clks` and `early_mod_clks`.
- `cpg_mssr_probe()` finishes the normal probe path: it reuses or creates the common state, registers all core clocks, registers all module clocks, adds the OF cleanup action, creates the PM clock domain, and, unless the SoC is in RZ/A standby-control mode, registers reset-controller operations.
- Module clock enable/disable goes through `cpg_mstp_clock_endisable()`, which updates the appropriate control register under `rmw_lock`, then optionally polls the status register or uses RZ/T2H-specific readback and delay rules.
- System suspend saves the controlled SMSTPCR values and broadcasts `PM_EVENT_SUSPEND` over the raw notifier chain so special core clocks can snapshot state. Resume restores core clocks first, then rewrites only the SMSTPCR bits Linux owns and polls until enabled clocks are live again.

## Dependencies

- Common clock framework, OF clock-provider APIs, and `clk-div6` helper code.
- PM domain and PM clock helpers (`pm_genpd_*`, `pm_clk_*`) to attach clock references to device power domains.
- Reset-controller framework when `CONFIG_RESET_CONTROLLER` is enabled.
- PSCI-aware system suspend/resume behavior when both `CONFIG_PM_SLEEP` and `CONFIG_ARM_PSCI_FW` are enabled.
- Device-tree match data from the many exported `*_cpg_mssr_info` tables declared in the companion header.

## Integration Points

- Matches many SoC-specific compatibles through `cpg_mssr_match[]`, with each entry supplying a `struct cpg_mssr_info`.
- Exposes a two-cell clock provider where cell 0 distinguishes `CPG_CORE` versus `CPG_MOD` and cell 1 identifies the clock index.
- Exports an always-on generic PM domain that auto-attaches clocks referenced by consumer devices through their `clocks` property.
- Exports reset-control operations backed either by SRCR/SRSTCLR or MRCR-style registers.
- Uses the `cpg_mssr_pub.notifiers` chain so SoC-specific custom clock code can participate in suspend/resume save and restore.

## Risks

- Register-layout branching is pervasive. A bug in layout selection or table assignment can corrupt unrelated registers across very different Renesas families.
- Reserved-child handling intentionally marks certain module clocks `CLK_IGNORE_UNUSED` based on DT `status = "reserved"`. Incorrect firmware annotations can preserve clocks that Linux should manage, or disable clocks assigned to another world if the annotation is missing.
- The code assumes stable sparse-to-packed module index conversions. Any mismatch between DT numbering and the `MOD_CLK_PACK()` or `MOD_CLK_PACK_10()` scheme breaks both clock lookup and reset translation.
- Suspend/resume only restores bits Linux marked as under its control. If another agent changes overlapping control fields, Linux may preserve a stale snapshot.

## Test/Build Signals

- Build signal: the file is registered by `subsys_initcall(cpg_mssr_init)` and depends on the matched SoC config symbols to populate `cpg_mssr_match[]`.
- Probe signal: success requires the OF match data, mapped register resources, and the ability to register the OF clock provider and PM domain.
- Runtime signal: module-clock enable should clear the relevant MSTP bit and, for non-RZ/A non-RZ/T2H layouts, the corresponding status register bit should fall within the polling timeout.
- PM signal: suspend/resume should preserve SMSTPCR-controlled clocks and any special core clocks registered on `pub.notifiers`.
- Reset signal: `reset`, `assert`, `deassert`, and `status` must behave differently but consistently across SRCR/SRSTCLR and MRCR-based hardware families.
