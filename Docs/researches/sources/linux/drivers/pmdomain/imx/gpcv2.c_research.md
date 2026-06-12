# Research: sources/linux/drivers/pmdomain/imx/gpcv2.c

## Purpose
This file implements the i.MX7D and i.MX8M-family GPCv2/PGC power-domain controller. It provides per-domain power sequencing using PGC request registers, CPU-domain mapping bits, optional regulators, resets, clocks, and ADB400 handshake bits, then registers each domain as a generic PM-domain provider.

## Important APIs/Data Structures
`struct imx_pgc_domain` embeds `struct generic_pm_domain` and stores regmap, register layout, regulator, reset control, bulk clocks, PGC bitmask, request/mapping/handshake bits, voltage, keep-clocks policy, device, and selected PUP/PDN register offsets. `struct imx_pgc_regs` abstracts map, power-up, power-down, and handshake registers. `struct imx_pgc_domain_data` collects SoC domain arrays and regmap access tables.

Important callbacks are `imx_pgc_power_up`, `imx_pgc_power_down`, `imx_pgc_domain_probe`, `imx_pgc_domain_remove`, suspend/resume helpers, and `imx_gpcv2_probe`. Static domain tables cover i.MX7, i.MX8MQ, i.MX8MM, i.MX8MN, and i.MX8MP power-domain IDs.

## Control Flow
Top-level probe maps GPC registers, creates a restricted regmap from SoC data, finds the `pgc` child node, and creates one child platform device per enabled DT child `reg` index. The child probe gets optional regulator, clocks, reset controls, enables runtime PM, maps the domain to the CPU cluster when needed, initializes genpd as initially off, and registers a simple OF provider.

Power-up resumes the PGC device, enables the regulator, asserts reset, enables reset clocks, requests PGC power-up when `bits.pxx` is present, polls for request completion, clears PCR bits for each PGC slot, deasserts reset, requests ADB400 power-up when applicable, delays for handshake completion, and disables clocks unless `keep_clocks` is set. Power-down enables clocks if needed, requests ADB400 power-down and polls for ack deassertion, sets PCR bits, requests PGC power-down and polls, disables clocks/regulator, and runtime-suspends the domain device.

## Dependencies
The driver depends on platform devices, OF child-node enumeration, MMIO regmap with access tables, regulators, resets, clocks, runtime PM, generic PM domains, and dt-binding power-domain indices for i.MX7 and i.MX8M variants.

## Integration Points
It is built by `CONFIG_IMX_GPCV2_PM_DOMAINS` and binds to `fsl,imx7d-gpc`, `fsl,imx8mm-gpc`, `fsl,imx8mn-gpc`, `fsl,imx8mp-gpc`, and `fsl,imx8mq-gpc`. Block-control drivers attach to GPCv2 domains by name and use runtime PM/notifiers to satisfy sequencing requirements. Consumer drivers attach through DT `power-domains` on the child PGC provider nodes.

## Risks
The PGC register offsets and bit assignments are SoC-specific hardware contracts; incorrect binding IDs can power the wrong island. ADB400 power-up intentionally uses delay rather than a full ack poll because some block-control clocks must be configured elsewhere, so sequencing depends on companion drivers. `keep_clocks` domains alter clock lifetime and can expose imbalance bugs. Error paths must unwind regulator, clocks, runtime PM, and CPU mapping bits. This corpus snapshot shows duplicated lines around at least one poll and i.MX8MN table entry, which is a build-risk signal.

## Test/Build Signals
Build with `CONFIG_IMX_GPCV2_PM_DOMAINS`, regulators, reset, clock, runtime PM, and each supported dt-binding header. Runtime tests should cover valid and out-of-range child `reg` values, optional regulators and resets, timeout paths for PUP/PDN and handshake polls, suspend/resume runtime PM holds, block-control companion interaction, and provider removal unmapping CPU-domain bits.
