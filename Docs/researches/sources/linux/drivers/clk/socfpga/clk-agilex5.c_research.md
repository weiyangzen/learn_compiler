# Research: sources/linux/drivers/clk/socfpga/clk-agilex5.c

## Purpose
This file is the top-level clock-manager driver for Agilex5. It defines that platform's PLLs, intermediate free clocks, software-gated outputs, and probe-time registration sequence using the newer parent-name-based Agilex5 descriptor format.

## Important APIs/Data Structures
- Static parent-name arrays such as `boot_pll_parents`, `core0_free_mux`, `noc_mux`, `usb31_mux`, and several one-parent helper arrays encode the Agilex5 clock graph.
- Descriptor tables `agilex5_pll_clks`, `agilex5_main_perip_c_clks`, `agilex5_main_perip_cnt_clks`, and `agilex5_gate_clks` are the core topology input.
- Registration helpers `agilex5_clk_register_pll()`, `agilex5_clk_register_c_perip()`, `agilex5_clk_register_cnt_perip()`, and `agilex5_clk_register_gate()` delegate to shared constructor code and store results in the onecell table.
- `agilex5_clkmgr_init()` performs the full registration pass for one device instance.

## Control Flow
Probe uses DT match data to pick `agilex5_clkmgr_init()`, which maps the register block, allocates `struct stratix10_clock_data`, initializes all entries to `ERR_PTR(-ENOENT)`, then registers clocks in layered order: PLLs, main/peripheral PLL counters, non-software-gated intermediate clocks, and finally software-gated endpoints.

The driver then exposes the populated table through `of_clk_add_hw_provider()`. Registration order matters because later gates reference earlier intermediate clocks such as `core*_free_clk`, `l4_*_clk`, `dfi_clk`, and the various EMAC/USB free clocks.

## Dependencies
- Linux platform-driver and DT infrastructure.
- Shared descriptor types and constructors from `stratix10-clk.h`, `clk.h`, `clk-pll-s10.c`, `clk-periph-s10.c`, and `clk-gate-s10.c`.
- Clock IDs from `dt-bindings/clock/intel,agilex5-clkmgr.h`.

## Integration Points
- Publishes the Agilex5 clock-manager provider used by downstream DT consumers.
- Reuses the same shared helper layer as Stratix10/Agilex while switching to descriptor structs that carry raw parent-name arrays.

## Risks
- The table volume is high, and many clocks are semantically similar, so ID or parent-array mismatches are easy to introduce.
- The driver tolerates per-clock registration failures and keeps going, which can mask incomplete providers during early bring-up.
- Some clocks are flagged critical or intentionally ungated for platform safety; changing those descriptors can break boot stability.

## Test/Build Signals
- Probe success and provider publication are the main positive signals.
- Each registration helper prints the failing clock name when a constructor returns an error.
- No standalone tests exist; hardware consumers of DDR, EMAC, USB, timer, and interconnect clocks provide practical coverage.
