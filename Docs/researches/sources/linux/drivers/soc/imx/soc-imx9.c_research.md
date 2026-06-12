# Research: sources/linux/drivers/soc/imx/soc-imx9.c

## Purpose
This file registers NXP i.MX9 SoC identity information. It obtains SoC id, revision, and 128-bit UID via an ARM SMCCC call and exposes them through the SoC bus.

## Important APIs and Data Structures
`imx9_soc_probe` allocates `struct soc_device_attribute`, calls `soc_attr_read_machine`, invokes `arm_smccc_smc(IMX_SIP_GET_SOC_INFO)`, formats SoC id, revision, and serial number, and calls `soc_device_register`. `imx9_soc_match` lists root compatibles for i.MX93, i.MX94, i.MX95, and i.MX952.

## Control Flow
`imx9_soc_init` returns early unless the root machine matches an i.MX9 compatible. It registers a platform driver and synthetic platform device. Probe reads machine metadata, queries firmware, validates `SMCCC_RET_SUCCESS`, derives id and major/minor revision from `res.a1`, formats the UID from `res.a2` and `res.a3`, and registers the SoC device.

## Dependencies
The file depends on OF, platform driver infrastructure, ARM SMCCC firmware support, and SoC bus support.

## Integration Points
The firmware SMC call is the source of identity data. The registered SoC device exposes attributes to user space and other kernel consumers.

## Risks
If firmware does not implement or fails the SMC, probe fails. The `SOC_REV_MAJOR` macro subtracts `0x9` from a 4-bit field, so unexpected firmware encodings could produce surprising revisions. As with i.MX8M, synthetic platform registration must unwind cleanly on failures.

## Test and Build Signals
Build with `CONFIG_SOC_IMX9`. Runtime signals include successful probe on matching i.MX9 boards, valid SoC bus attributes, and clear `dev_err_probe` output if the SMC fails.
