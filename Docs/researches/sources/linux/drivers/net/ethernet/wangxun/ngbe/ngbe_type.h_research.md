# Research: sources/linux/drivers/net/ethernet/wangxun/ngbe/ngbe_type.h

## Purpose
`ngbe_type.h` defines ngbe PF device IDs, subsystem IDs, register offsets, queue/ring limits, descriptor defaults, interrupt masks, and cross-file prototypes.

## important APIs/data structures
Important definitions include `NGBE_DEV_ID_*`, `NGBE_SUBID_*`, EEPROM/checksum registers, GPIO registers, misc interrupt bits, PHY config register mapping, queue limits (`NGBE_MAX_RX_QUEUES`, `NGBE_MAX_TX_QUEUES`), descriptor defaults/min/max, `NGBE_MAX_VFS_DRV_LIMIT`, and prototypes for `ngbe_down()`, `ngbe_up()`, and `ngbe_setup_tc()`.

## control flow
The header has no direct logic. It drives control flow indirectly by defining values used in probe device matching, reset, IRQ enable/dispatch, EEPROM validation, MDIO access, queue allocation, and SR-IOV limits.

## Dependencies
The header includes Linux types and netdevice definitions and is consumed by ngbe main, hardware, MDIO, and ethtool files.

## integration points
`ngbe_main.c` uses device IDs, queue limits, VF limit, and lifecycle prototypes. `ngbe_hw.c` uses reset/GPIO/EEPROM definitions. `ngbe_mdio.c` uses PHY and link speed registers.

## Risks
Constants must match hardware. `NGBE_MAX_VFS_DRV_LIMIT` is 7, which ties directly into shared-vector logic in the main interrupt path. Incorrect register masks can cause failed probe, broken link, or lost interrupts.

## test/build signals
Build signal is all ngbe objects compiling against this header. Runtime validation includes matching supported PCI IDs, reset completion, MDIO access, interrupt delivery, ring sizing through ethtool, and SR-IOV enable up to the advertised VF limit.
