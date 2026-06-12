# Research: sources/linux/drivers/pmdomain/marvell/pxa1908-power-controller.c

## Purpose
This auxiliary-bus driver registers the Marvell PXA1908 APMU power domains as Linux generic PM domains. It covers six domains: `vpu`, `gpu`, `gpu2d`, `isp`, `dsi`, and `audio`, using APMU syscon registers to toggle ordinary power islands plus special-case DSI PHY and audio clock bits.

## Important APIs/Data Structures
`struct pxa1908_pd_ctrl` owns the onecell provider array, parent regmap, and device pointer. `struct pxa1908_pd_data` records per-domain clock/reset register offset, power-status bit, hardware-mode bit, `keep_on`, and dt-bindings ID. `struct pxa1908_pd` embeds `struct generic_pm_domain` and tracks initialization for cleanup. Main APIs are `pm_genpd_init()`, `pm_genpd_remove()`, `of_genpd_add_provider_onecell()`, `syscon_node_to_regmap()`, and regmap bit helpers.

## Control Flow
`pxa1908_pd_probe()` allocates controller state, obtains the parent APMU regmap, fills `genpd_onecell_data`, and initializes all static `domains[]` entries. Generic domains call `pxa1908_pd_power_on()`/`pxa1908_pd_power_off()`, which set hardware mode, toggle `APMU_PWR_CTRL_REG`, and poll `APMU_PWR_STATUS_REG`. DSI and audio bypass the common power-status flow and only set or clear their dedicated bits. Probe synchronizes hardware to table defaults: `keep_on` domains are powered on; unexpected default-on domains are powered off. Remove walks domains in reverse, powers off non-keep-on active domains, and removes genpds.

## Dependencies
The driver depends on the auxiliary device named `clk_pxa1908_apmu.power`, the parent OF node being a syscon-backed APMU regmap, Linux genpd, and `dt-bindings/power/marvell,pxa1908-power.h` IDs. It uses module auxiliary-driver registration, so the clock/APMU MFD side must instantiate the auxiliary device.

## Integration Points
The provider is added to the parent OF node, so consumers reference the APMU node's `power-domains` cells. The `domains[]` index order must match the Marvell binding IDs. DSI is marked `GENPD_FLAG_ALWAYS_ON` and `keep_on` until a DSI driver exists, making it a policy integration point as display support evolves.

## Risks
The static global `domains[]` is mutated at runtime, so the driver assumes one PXA1908 APMU instance. Register offsets and status bits are hardware-specific; a wrong binding ID or bit position can leave blocks powered incorrectly. The DSI/audio special paths do not poll status, so failures are only regmap-write failures. Cleanup ignores errors from forced power-off but reports genpd removal failures.

## Test/Build Signals
Build coverage comes from compiling the Marvell PM domain driver with auxiliary bus, regmap, OF, and genpd enabled. Runtime signals are probe success, onecell provider registration, absence of timeout messages for `vpu`, `gpu`, `gpu2d`, and `isp`, and expected default-off warnings only when firmware left a domain on.
