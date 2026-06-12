# Research: sources/linux/drivers/pmdomain/imx/imx93-blk-ctrl.c

## Purpose
This file implements i.MX91/i.MX93 media block-control PM domains. It controls shared bus clocks, per-domain clocks, soft resets, block clock gates, runtime PM for the block controller itself, and media QoS register priorities, then exposes the media subdomains through a onecell generic PM-domain provider.

## Important APIs/Data Structures
`struct imx93_blk_ctrl` stores device, regmap, shared clocks, domain array, and onecell data. `struct imx93_blk_ctrl_domain_data` describes each subdomain's name, clocks, reset mask, clock mask, and optional QoS entries. `struct imx93_blk_ctrl_qos` describes QoS register offset and priority fields. `struct imx93_blk_ctrl_data` provides match-data domain tables, skip mask, shared clock names, and regmap access table.

Key callbacks are `imx93_blk_ctrl_set_qos`, `imx93_blk_ctrl_power_on`, `imx93_blk_ctrl_power_off`, `imx93_blk_ctrl_probe`, and devm cleanup actions `imx93_release_genpd_provider` and `imx93_release_pm_genpd`.

## Control Flow
Probe maps the MMIO resource, creates a restricted regmap, allocates domain and onecell arrays, gets shared bus clocks, skips unavailable domains according to match-data `skip_mask`, gets per-domain clocks, initializes each genpd as off, sets a separate lock class, enables runtime PM on the controller, registers a onecell provider, and populates child devices.

Power-on enables shared bus clocks and per-domain clocks, resumes the controller through runtime PM, clears the clock-gate mask, releases soft resets, and writes configured QoS priorities. Power-off asserts resets, sets clock-gate bits, puts runtime PM, and disables per-domain and shared clocks.

## Dependencies
The driver depends on MMIO regmap, clocks, runtime PM, generic PM domains, OF platform population, devm cleanup actions, sizes helpers, and `dt-bindings/power/fsl,imx93-power.h`. Match data supports both `fsl,imx91-media-blk-ctrl` and `fsl,imx93-media-blk-ctrl`.

## Integration Points
The driver provides media block PM domains to display/camera/image child devices and relies on parent PM-domain/runtime PM infrastructure around the block-controller device. The i.MX91 match data reuses the i.MX93 table but skips MIPI DSI and PXP domains.

## Risks
The clock-gate semantics are inverted in comments relative to many drivers: power-on clears `BLK_CLK_EN` bits while power-off sets them. QoS register writes assume priority fields are adjacent default/config nibbles. Skipped domains leave NULL entries in onecell data, so consumers of skipped indices must receive `-ENOENT`. This source snapshot contains a duplicated `devm_kcalloc` line in the displayed probe, which is a build-risk signal.

## Test/Build Signals
Build with `CONFIG_IMX9_BLK_CTRL`, clocks, runtime PM, and i.MX93 power bindings. Runtime tests should cover i.MX91 skip-mask behavior, every i.MX93 media subdomain, QoS programming for PXP/LCDIF/ISI, provider removal via devm actions, child population, and repeated runtime PM power cycles.
