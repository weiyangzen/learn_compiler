# Research: sources/linux/drivers/soc/imx/soc-imx8m.c

## Purpose
This file registers NXP i.MX8M family SoC identity information. It reads model, SoC type, revision, and UID from OCOTP or ATF/SMC sources and optionally registers an i.MX CPU frequency platform device.

## Important APIs and Data Structures
`struct imx8_soc_data` provides per-compatible name, OCOTP compatible string, revision callback, and UID callback. `struct imx8_soc_drvdata` stores an OCOTP mapping and clock. The driver uses `soc_device_register`, `soc_attr_read_machine`, `arm_smccc_smc` for i.MX8MQ ATF revision fallback, OCOTP MMIO reads, and devm cleanup actions.

## Control Flow
`imx8_soc_init` first checks OF machine compatibility against i.MX8M compatibles, registers a synthetic platform driver and device, and returns early on non-i.MX8M hardware. Probe allocates attributes and driver data, reads the machine string, gets match data, maps and clocks the OCOTP block, reads revision and UID, unprepares OCOTP, formats revision and serial number, registers the SoC device, and optionally registers `imx-cpufreq-dt` when configured.

## Dependencies
The driver depends on OF, platform devices, clk APIs, sys_soc, ARM SMCCC when available, and SoC bus support. It expects OCOTP and, for some revisions, ANATOP nodes to be present.

## Integration Points
The OF root compatible selects i.MX8MQ/MM/MN/MP data. The SoC bus exposes identity to user space. Optional `imx-cpufreq-dt` registration integrates with CPU frequency support.

## Risks
Missing OCOTP or clock resources abort probe. i.MX8MQ revision may be unavailable if both ATF SMC and magic fuse fallback fail, yielding "unknown". The i.MX8MP UID path fills two 64-bit words while other variants use one, so serial formatting depends on nonzero upper UID. The init function creates a synthetic platform device and must unregister the driver on failure.

## Test and Build Signals
Build with `CONFIG_SOC_IMX8M`. Runtime signals include the "SoC: ... revision ..." log, populated SoC bus attributes, successful cpufreq platform device creation when enabled, and early no-op behavior on non-i.MX8M boards.
