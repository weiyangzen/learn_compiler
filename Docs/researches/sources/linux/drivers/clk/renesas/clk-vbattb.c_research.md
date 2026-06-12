# Research: sources/linux/drivers/clk/renesas/clk-vbattb.c

## Purpose
This file implements the Renesas VBATTB clock driver for a battery-backed clock island. It validates crystal load capacitance settings, programs the VBATTB oscillator block, and exports four related clocks.

## Important APIs/Data Structures
- `struct vbattb_clk` stores the mapped register base and spinlock.
- `vbattb_clk_validate_load_capacitance()` maps DT femtofarad values to hardware field encodings.
- `vbattb_clk_probe()` registers `xc`, `xbyp`, `mux`, and `vbattclk`.
- `vbattb_clk_action()` is a managed cleanup hook that reasserts reset, drops runtime PM, and removes the clock provider.

## Control Flow
Probe reads optional `quartz-load-femtofarads`, validates it, maps registers, enables runtime PM, deasserts reset, installs a cleanup action, registers the gate/fixed-factor/mux/gate clock chain, programs the load-capacitance field, and publishes a onecell clock provider.

## Dependencies
The driver depends on runtime PM, reset-controller APIs, devm CCF helpers, DT bindings for `renesas,r9a08g045-vbattb`, and low-level MMIO access.

## Integration Points
It matches `renesas,r9a08g045-vbattb`. The exported critical `vbattclk` feeds the RTC counter path, while `rtx` is consumed as the parent input clock from DT.

## Risks
The probe performs hardware programming and power-management transitions before publishing clocks, so failures can leave the block partially initialized. The allowed capacitance values are intentionally narrow, and invalid DT values fail probe outright.

## Test/Build Signals
Build signals are successful compile/link with PM and reset support. Runtime signals are probe success, correct oscillator configuration, provider creation, and the critical `vbattclk` remaining enabled for RTC use.
