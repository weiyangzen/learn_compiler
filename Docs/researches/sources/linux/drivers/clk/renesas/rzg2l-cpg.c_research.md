# Research: sources/linux/drivers/clk/renesas/rzg2l-cpg.c

## Purpose

This file implements the Renesas RZ/G2L-family CPG driver. It registers custom PLL, divider, mux, SD-mux, DSI, and module clocks; tracks shared module-stop state; exposes reset-controller operations; and provides an always-on PM clock domain for device consumers described in the CPG node.

## Important APIs/Data Structures

- `struct rzg2l_cpg_priv` owns the mapped register block, spinlock, registered clock array, reset-controller instance, PM domain, SoC description pointer, and cached PLL5/DSI coordination parameters.
- `struct clk_hw_data`, `struct sd_mux_hw_data`, `struct div_hw_data`, `struct dsi_div_hw_data`, `struct pll5_mux_hw_data`, `struct sipll5`, and `struct pll_clk` are per-clock wrappers used by the custom `clk_ops`.
- `struct mod_clock` models each module gate, including optional sibling coupling, optional shared `struct mstop`, shared-MSTOP peer lists, ON/MON register coordinates, and software-enabled state for coupled clocks.
- `struct mstop` holds one shared MSTOP configuration and an atomic reference count so multiple module clocks can coordinate standby bits safely.
- `rzg2l_cpg_register_core_clk()` and `rzg2l_cpg_register_mod_clk()` are the main table-driven registration functions that translate `struct rzg2l_cpg_info` into CCF objects.
- `__rzg2l_cpg_assert()` implements reset hardware sequencing, monitor polling, and critical-reset bypass behavior.

## Control Flow

- Probe allocates `rzg2l_cpg_priv`, maps the register resource, allocates the combined clock array, initializes every slot to `-ENOENT`, and stores the selected `struct rzg2l_cpg_info`.
- Probe then registers all core clocks first. Generic fixed-factor clocks are handled directly, while custom types such as `CLK_TYPE_G3S_DIV`, `CLK_TYPE_SD_MUX`, `CLK_TYPE_SIPLL5`, `CLK_TYPE_PLL5_4_MUX`, `CLK_TYPE_DSI_DIV`, and PLL variants use dedicated helper registration functions and custom `clk_ops`.
- Notifier-backed clock types use `rzg2l_register_notifier()` so pre-rate-change safety rules can be enforced. For example, SD muxes temporarily transition through a safe 266 MHz source, and some dividers automatically avoid invalid divide-by-1 states for specific parent rates.
- Module clocks are registered after core clocks. Each clock may allocate or reuse a shared `mstop`, discover a sibling when the hardware exposes coupled clocks, and attach itself to any other clocks sharing the same MSTOP bitfield.
- After all module clocks exist, `rzg2l_mod_clock_init_mstop()` reconciles the software MSTOP counters with the boot state so disabled clocks leave the associated modules in standby and shared counters start from a sane baseline.
- Probe then registers the OF clock provider, creates the PM domain, registers the reset controller, deasserts critical resets immediately, and exposes a debugfs `mstop` file.
- Resume re-deasserts critical resets and re-enables critical clocks before recalculating MSTOP state, matching the driver’s boot-time assumptions.

## Dependencies

- Common clock framework primitives for fixed-factor clocks, muxes, dividers, notifiers, and provider registration.
- Reset-controller framework for OF reset export.
- Generic PM domain and PM clock helpers for automatic consumer clock attachment.
- Device-tree bindings from `dt-bindings/clock/renesas-cpg-mssr.h`.
- Debugfs support for the MSTOP diagnostics file.
- Architecture-independent polling and timing helpers such as `readl_poll_timeout_atomic()` and `udelay()`.

## Integration Points

- Matches several RZ/G2L-family compatibles, each supplying a `struct rzg2l_cpg_info` via OF match data.
- Exposes a two-cell OF clock provider through `rzg2l_cpg_clk_src_twocell_get()`, serving both core and module clocks.
- Exposes OF reset-controller services using indices from the SoC reset table.
- Creates an always-on generic PM domain that scans consumer `clocks` properties and auto-attaches PM clocks unless the module is listed in `no_pm_mod_clks`.
- Exports `rzg2l_cpg_dsi_div_set_divider()` for other code that needs to coordinate DSI divider target programming.

## Risks

- Shared MSTOP handling is the most delicate part of the driver. Incorrect refcounting or peer-list construction can power down a shared hardware block while another module clock still depends on it.
- Coupled clocks use software `enabled` state to avoid double-programming one ON/OFF bit. That means enable-state correctness depends on the driver seeing every coupled participant and preserving sibling links.
- Several rate-change safety rules are encoded in notifiers rather than in pure clock topology. If those notifiers are not registered or the underlying assumptions change, the driver can program forbidden transitional states.
- Reset behavior differs depending on whether monitor registers exist, whether a dedicated monitor bit exists, or whether only a fixed delay is available. Bugs in the SoC description tables can make reset status unreliable.

## Test/Build Signals

- Build signal: this file is entered via `subsys_initcall(rzg2l_cpg_init)` and requires the matched SoC config symbols plus debugfs, PM-domain, and reset infrastructure to compile fully.
- Probe signal: success requires a valid `struct rzg2l_cpg_info`, mapped MMIO, successful clock-provider registration, PM-domain registration, and reset-controller registration.
- Runtime signal: enabling a module clock with `has_clk_mon_regs` set should cause the corresponding `CLK_MON` bit to assert within the polling timeout.
- Debug signal: the `mstop` debugfs file should reflect enable counts, shared-MSTOP groups, and raw MSTOP register state in a way that matches driver actions.
- Resume signal: after system sleep, critical resets should be deasserted and critical clocks re-enabled before dependent consumers resume.
