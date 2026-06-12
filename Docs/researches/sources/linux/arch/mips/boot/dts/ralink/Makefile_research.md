# Research: sources/linux/arch/mips/boot/dts/ralink/Makefile

## Purpose
Enumerates DTB outputs for this vendor-specific MIPS device-tree subdirectory.

## Important APIs/Data Structures
- Build declarations: `dtb-$(CONFIG_DTB_RT2880_EVAL) = rt2880_eval.dtb`, `dtb-$(CONFIG_DTB_RT305X_EVAL) = rt3052_eval.dtb`, `dtb-$(CONFIG_DTB_RT3883_EVAL) = rt3883_eval.dtb`, `dtb-$(CONFIG_DTB_MT7620A_EVAL) = mt7620a_eval.dtb`, `dtb-$(CONFIG_DTB_OMEGA2P) = omega2p.dtb`, `dtb-$(CONFIG_DTB_VOCORE2) = vocore2.dtb`, `dtb-$(CONFIG_SOC_MT7621) = \`

## Control Flow
Control flow is build-time only: Kbuild variable assignments such as `dtb-$(CONFIG_DTB_RT2880_EVAL) = rt2880_eval.dtb`, `dtb-$(CONFIG_DTB_RT305X_EVAL) = rt3052_eval.dtb`, `dtb-$(CONFIG_DTB_RT3883_EVAL) = rt3883_eval.dtb`, `dtb-$(CONFIG_DTB_MT7620A_EVAL) = mt7620a_eval.dtb`, `dtb-$(CONFIG_DTB_OMEGA2P) = omega2p.dtb`, `dtb-$(CONFIG_DTB_VOCORE2) = vocore2.dtb`, `dtb-$(CONFIG_SOC_MT7621) = \` decide which objects or helper tools are emitted.

## Dependencies
- Dependencies are mostly implicit through build inclusion and standard architecture headers.

## Integration Points
Controls which sibling objects or dtbs are built.

## Risks
- Incorrect Kbuild declarations can silently omit required objects or DTBs from a configuration.

## Test/Build Signals
- Build signal: the listed `dtb-*` assignments determine which DTB artifacts are emitted.
