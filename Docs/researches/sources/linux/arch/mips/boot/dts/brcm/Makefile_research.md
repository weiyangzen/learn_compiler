# Research: sources/linux/arch/mips/boot/dts/brcm/Makefile

## Purpose
Enumerates DTB outputs for this vendor-specific MIPS device-tree subdirectory.

## Important APIs/Data Structures
- Build declarations: `dtb-$(CONFIG_DT_BCM93384WVG) = bcm93384wvg.dtb`, `dtb-$(CONFIG_DT_BCM93384WVG_VIPER) = bcm93384wvg_viper.dtb`, `dtb-$(CONFIG_DT_BCM96368MVWG) = bcm96368mvwg.dtb`, `dtb-$(CONFIG_DT_BCM9EJTAGPRB) = bcm9ejtagprb.dtb`, `dtb-$(CONFIG_DT_BCM97125CBMB) = bcm97125cbmb.dtb`, `dtb-$(CONFIG_DT_BCM97346DBSMB) = bcm97346dbsmb.dtb`, `dtb-$(CONFIG_DT_BCM97358SVMB) = bcm97358svmb.dtb`, `dtb-$(CONFIG_DT_BCM97360SVMB) = bcm97360svmb.dtb`, `dtb-$(CONFIG_DT_BCM97362SVMB) = bcm97362svmb.dtb`, `dtb-$(CONFIG_DT_BCM97420C) = bcm97420c.dtb`

## Control Flow
Control flow is build-time only: Kbuild variable assignments such as `dtb-$(CONFIG_DT_BCM93384WVG) = bcm93384wvg.dtb`, `dtb-$(CONFIG_DT_BCM93384WVG_VIPER) = bcm93384wvg_viper.dtb`, `dtb-$(CONFIG_DT_BCM96368MVWG) = bcm96368mvwg.dtb`, `dtb-$(CONFIG_DT_BCM9EJTAGPRB) = bcm9ejtagprb.dtb`, `dtb-$(CONFIG_DT_BCM97125CBMB) = bcm97125cbmb.dtb`, `dtb-$(CONFIG_DT_BCM97346DBSMB) = bcm97346dbsmb.dtb`, `dtb-$(CONFIG_DT_BCM97358SVMB) = bcm97358svmb.dtb`, `dtb-$(CONFIG_DT_BCM97360SVMB) = bcm97360svmb.dtb` decide which objects or helper tools are emitted.

## Dependencies
- Dependencies are mostly implicit through build inclusion and standard architecture headers.

## Integration Points
Controls which sibling objects or dtbs are built.

## Risks
- Incorrect Kbuild declarations can silently omit required objects or DTBs from a configuration.

## Test/Build Signals
- Build signal: the listed `dtb-*` assignments determine which DTB artifacts are emitted.
