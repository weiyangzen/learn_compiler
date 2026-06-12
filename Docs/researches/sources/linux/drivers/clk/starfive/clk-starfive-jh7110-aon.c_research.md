# Research: sources/linux/drivers/clk/starfive/clk-starfive-jh7110-aon.c

## Purpose
This file registers the always-on clock controller for JH7110, covering AON-side APB, RTC, OTPC, and GMAC0-related clocks.

## Important APIs/Data Structures
`jh7110_aonclk_data[]` is the local topology table. The driver uses `struct jh71x0_clk_priv` for register-backed clocks and calls `jh7110_reset_controller_register()` to publish the paired reset controller as an auxiliary device.

## Control Flow
`jh7110_aoncrg_probe()` allocates private storage, maps registers, loops over all local clock descriptors, resolves parents either to internal clocks or external firmware names like `osc`, `stg_axiahb`, and `rtc_osc`, registers each clock, adds the OF provider, and finally registers the `rst-aon` reset auxiliary device.

## Dependencies
It depends on the shared JH71X0 helper layer, `clk-starfive-jh7110.h` for reset helper declarations, the JH7110 CRG binding header, and generic platform/clock support.

## Integration Points
The driver binds to `starfive,jh7110-aoncrg`. It exports clocks with `devm_of_clk_add_hw_provider()` and also integrates reset functionality by creating the `rst-aon` auxiliary device with ID 1.

## Risks
The external-parent name mapping is explicit and small but still brittle. The file also couples clock registration and reset-controller publication; a late failure after clock registration can leave integration asymmetry during probe error handling.

## Test/Build Signals
Signals include successful module probe, correct provider registration for all `JH7110_AONCLK_END` clocks, and successful auxiliary reset device creation. Runtime checks should confirm RTC path selection and GMAC0 RMII/RGMII mux behavior.
