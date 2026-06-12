# Research: sources/linux/drivers/net/ethernet/cavium/thunder/Makefile

## Purpose

This Makefile defines the kernel build objects for Cavium Thunder Ethernet drivers, including RGX, BGX, NIC physical function, and NIC virtual function modules.

## Important APIs/Data Structures

- `obj-$(CONFIG_THUNDER_NIC_RGX) += thunder_xcv.o`
- `obj-$(CONFIG_THUNDER_NIC_BGX) += thunder_bgx.o`
- `obj-$(CONFIG_THUNDER_NIC_PF) += nicpf.o`
- `obj-$(CONFIG_THUNDER_NIC_VF) += nicvf.o`
- `nicpf-y := nic_main.o` builds the PF module from `nic_main.c`.
- `nicvf-y := nicvf_main.o nicvf_queues.o nicvf_ethtool.o` builds the VF module from core, queue, and ethtool files.

## Control Flow

- Kbuild includes objects according to the selected `CONFIG_THUNDER_NIC_*` symbols.
- When PF support is enabled, `nic_main.o` is linked into `nicpf`.
- When VF support is enabled, the VF driver is linked from main, queue, and ethtool components.

## Dependencies

- Depends on Thunder NIC Kconfig symbols.
- PF and VF modules share headers such as `nic.h`, `nic_reg.h`, and queue/BGX definitions.
- BGX/RGX objects provide physical-interface support used by PF/VF code.

## Integration Points

- Provides build-level separation between PF mailbox/configuration logic and VF netdev/queue/ethtool logic.
- Parent Cavium Ethernet build logic includes this directory when Thunder NIC support is selected.

## Risks

- Adding a new VF support file without updating `nicvf-y` will compile locally referenced declarations but fail at link or runtime feature availability.
- PF/VF configuration combinations need build testing because headers are shared but objects are controlled independently.

## Test/Build Signals

- Build signal: `CONFIG_THUNDER_NIC_PF` should produce `nicpf`, and `CONFIG_THUNDER_NIC_VF` should produce `nicvf`.
- Runtime signal: PF PCI driver registration comes from `nic_main.c`; VF ethtool operations are present only when `nicvf_ethtool.o` is linked.
- Failure signal: unresolved symbols in Thunder NIC builds usually indicate missing object membership in this Makefile or disabled companion config.
