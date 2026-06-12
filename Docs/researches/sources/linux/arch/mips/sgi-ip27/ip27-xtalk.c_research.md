# Research: sources/linux/arch/mips/sgi-ip27/ip27-xtalk.c

## Purpose
Discovers Xtalk/Xbow widgets on IP27 systems and registers bridge-related platform devices. The implementation is organized around entry points like `bridge_platform_create`, `probe_one_port`, `xbow_probe`, `xtalk_probe_node`, which is how this file plugs its machine-specific logic into generic MIPS code.

## Important APIs/Data Structures
Primary routines are `bridge_platform_create`, `probe_one_port`, `xbow_probe`, `xtalk_probe_node`, `xtalk_init`. notable register or flag macros include `XBOW_WIDGET_PART_NUM`, `XXBOW_WIDGET_PART_NUM`, `BASE_XBOW_PORT`.

## Control Flow
Entry into the file is visible through init hooks such as `arch_initcall(xtalk_init)`. Initialization creates platform-visible buses or devices, fills in resources or firmware properties, and leaves runtime ownership to the drivers bound against those objects.

## Dependencies
Direct dependencies include `linux/kernel.h`, `linux/smp.h`, `linux/platform_device.h`, `linux/platform_data/sgi-w1.h`, `linux/platform_data/xtalk-bridge.h`, `asm/sn/addrs.h`, `asm/sn/types.h`, `asm/sn/klconfig.h`. Those headers tie the file into generic Linux subsystems such as IRQ, clockevents, memblock, platform devices, reboot, firmware, or SoC registration depending on the local role.

## Integration Points
This file integrates with the rest of the kernel because Boot integration is explicit through `arch_initcall(xtalk_init)`.

## Risks
Resource or enumeration errors can misdescribe hardware to generic drivers, leading to probe failures or incorrect runtime bindings.

## Test/Build Signals
Build-time confidence comes from compiling this file together with includes like `linux/kernel.h`, `linux/smp.h`, `linux/platform_device.h`, `linux/platform_data/sgi-w1.h`, plus init-hook registration through `arch_initcall(xtalk_init)`. Runtime evidence depends on booting the target platform and exercising the relevant subsystem path because these files generally have no unit tests.
