# Research: sources/linux/arch/arm/mach-s3c/setup-sdhci-gpio-s3c64xx.c

## Purpose
Set all the necessary GPG pins to special-function 2.

## Important APIs/Data Structures
- functions: s3c64xx_setup_sdhci0_cfg_gpio, s3c64xx_setup_sdhci1_cfg_gpio, s3c64xx_setup_sdhci2_cfg_gpio
- data structures: s3c_sdhci_platdata

## Control Flow
The main callable path is organized around s3c64xx_setup_sdhci0_cfg_gpio, s3c64xx_setup_sdhci1_cfg_gpio, s3c64xx_setup_sdhci2_cfg_gpio.

## Dependencies
- include dependencies: <linux/kernel.h>, <linux/types.h>, <linux/interrupt.h>, <linux/platform_device.h>, <linux/io.h>, <linux/gpio.h>, "gpio-cfg.h", "sdhci.h", "gpio-samsung.h"
- depends on the platform bus and static device registration model

## Integration Points
- integration is local: nearby machine files include or link this unit to complete board support

## Risks
- This translation unit touches low-level board or SoC state, so wrong register values, GPIO polarity, or callback ordering can break boot, suspend, or peripheral bring-up in ways that are hard to recover from remotely.

## Test/Build Signals
- Basic build coverage is that `setup-sdhci-gpio-s3c64xx.c` compiles and links with callers of s3c64xx_setup_sdhci0_cfg_gpio, s3c64xx_setup_sdhci1_cfg_gpio, s3c64xx_setup_sdhci2_cfg_gpio.
