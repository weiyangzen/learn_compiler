# Research: sources/linux/drivers/pmdomain/rockchip/pm-domains.c

## Purpose
This driver implements generic PM-domain support for Rockchip PMU power controllers across many SoCs. It turns device-tree domain nodes and SoC-specific register masks into genpd providers with clock, QoS, idle-request, regulator, and firmware coordination.

## Important APIs/Data Structures
`struct rockchip_domain_info` describes one domain's power/status/request/idle/ack masks, optional write masks, memory/repair status, clock ungate mask, offsets, wakeup behavior, and regulator requirement. `struct rockchip_pmu_info` describes SoC-wide register offsets and domain tables. `struct rockchip_pm_domain` wraps genpd plus clocks, QoS regmaps, node, supply, and PMU pointer. Exported APIs `rockchip_pmu_block()` and `rockchip_pmu_unblock()` coordinate with the DMC driver.

## Control Flow
Probe obtains the parent syscon regmap, configures optional transition counters, blocks DMC races during setup, walks child DT nodes, creates one genpd per `reg` ID, prepares domain clocks, captures QoS regmaps, initializes provider data, recursively adds subdomains, registers a onecell provider, and stores the singleton PMU for DMC coordination. Runtime power-off enables clocks, ungates domain clocks if needed, saves QoS registers, requests bus idle, toggles the PMU power bit, waits for status, gates helper clocks, and disables regulators when required. Runtime power-on reverses the sequence, including optional memory reset and QoS restore.

## Dependencies
The driver depends on syscon/regmap, generic PM domains, PM clocks, clock bulk APIs, regulators, OF child nodes with `reg` and optional `pm_qos`, Rockchip dt-binding IDs, ARM SMCCC discovery/calls, and Rockchip SiP constants.

## Integration Points
Device trees select SoC-specific `rockchip_pmu_info` by compatible string and describe domains as children. Devices attach to genpd providers and their clocks are managed via PM clock hooks. DMC/DRAM DVFS code can call `rockchip_pmu_block()` while firmware manipulates PMU idle registers.

## Risks
This file has broad hardware coverage and many mask variants; wrong masks or offsets can idle or power the wrong island. QoS save/restore must bracket power-off correctly. Regulator-backed domains are intentionally forced off at probe because state is unknown. SMCCC suspend configuration, memory chain reset, and DMC blocking are concurrency-sensitive.

## Test/Build Signals
Build with `CONFIG_ROCKCHIP_PM_DOMAINS`. Runtime signals include no invalid domain ID errors, successful onecell provider registration, correct subdomain links, no idle/ack timeout messages, stable DMC DVFS calls through `rockchip_pmu_block()`, and successful runtime PM cycles for GPU, VPU, display, NPU, and storage domains on matching SoCs.
