# Research: sources/linux/arch/arm/mach-omap2/vc.c

## Purpose
Implements the OMAP Voltage Controller runtime. It configures PRM-to-PMIC channel mappings, computes PMIC command encodings, programs OMAP3/OMAP4 sleep/off timing registers, initializes VC I2C signaling, and performs bypass-mode voltage scaling.

## Important APIs/Data Structures
Notable callable symbols: `OMAP4430_AUTO_CTRL_VDD_CORE`, `omap_vc_config_channel`, `read`, `write`, `omap_vp_update_errorgain`, `abs`, `udelay`, `omap_vc_pre_scale`.
Notable structs/types: `omap_vc_channel_cfg`, `voltagedomain`, `omap_vc_channel`, `omap3_vc_timings`, `omap3_vc`, `i2c_init_data`.
Notable constants/macros: `OMAP4430_VDD_IVA_I2C_DISABLE`, `OMAP4430_VDD_MPU_I2C_DISABLE`, `OMAP4430_VDD_CORE_I2C_DISABLE`, `OMAP4430_VDD_IVA_PRESENCE`, `OMAP4430_VDD_MPU_PRESENCE`, `OMAP4430_AUTO_CTRL_VDD_IVA`, `OMAP4430_AUTO_CTRL_VDD_MPU`, `OMAP4430_AUTO_CTRL_VDD_CORE`.

## Control Flow
Initialization starts in `omap_vc_init_channel()`: it copies PMIC addresses into the PRM registers, calculates ON/ONLP/RET/OFF VSEL encodings, programs command registers, sets up channel-config bits, and initializes shared VC I2C state. Runtime scaling via `omap_vc_bypass_scale()` calls `omap_vc_pre_scale()`, writes a bypass transaction, polls for VALID acknowledgement, then delays for PMIC slew in `omap_vc_post_scale()`. Separate OMAP3/OMAP4 helpers compute sleep/off timing registers and PMIC signaling policy.

## Dependencies
Direct include dependencies: `linux/kernel.h`, `linux/delay.h`, `linux/init.h`, `linux/bug.h`, `linux/io.h`, `asm/div64.h`, `iomap.h`, `soc.h`. These headers show the main coupling points for this file: Linux core facilities, SoC register descriptions, and sibling machine-layer APIs.

## Integration Points
This file integrates with the surrounding machine layer through the registration or helper symbols it calls/exports. Most visible integration points are `omap_vc_init_channel`.

## Risks
Uses polling and timing-sensitive waits, which are fragile across silicon revisions and difficult to exercise automatically; touches raw mmio registers directly, so wrong offsets or sequencing cause hard-to-debug boot/runtime failures; voltage-scaling bugs are high impact because they can destabilize the soc instead of failing cleanly.

## Test/Build Signals
## Test/build signals
heavily boot-path oriented (`__init`).
