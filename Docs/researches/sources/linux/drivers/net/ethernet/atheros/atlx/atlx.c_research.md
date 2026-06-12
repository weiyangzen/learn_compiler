# Research: sources/linux/drivers/net/ethernet/atheros/atlx/atlx.c

## Purpose

`atlx.c` contains shared helper code for older Attansic network drivers. Its opening comment states it is included like a header as a temporary hack, so it is guarded by `#ifndef ATLX_C` and defines static helpers that expect driver-specific types such as `struct atlx_adapter`, `struct atlx_hw`, and `struct atl1_hw` to be available from the including driver.

## Important APIs/data structures

The file defines common netdev helpers for MII ioctl dispatch, MAC address changes, link-change scheduling, multicast hash programming, interrupt-mask programming, TX timeout scheduling, VLAN feature synchronization, and VLAN MAC-control programming. It also declares a local `flash_table` of `struct atlx_spi_flash_dev` entries for Atmel, SST, and ST SPI flash command opcodes.

Important functions include `atlx_ioctl()`, `atlx_set_mac()`, `atlx_check_for_link()`, `atlx_set_multi()`, `atlx_irq_enable()`, `atlx_irq_disable()`, `atlx_clear_phy_int()`, `atlx_tx_timeout()`, `atlx_link_chg_task()`, `atlx_vlan_mode()`, `atlx_fix_features()`, and `atlx_set_features()`.

## Control flow

The including driver can wire these static helpers into its own netdev operations and workqueue setup. `atlx_ioctl()` forwards MII commands to `atlx_mii_ioctl()`. `atlx_set_mac()` refuses changes while the device is running, validates the Ethernet address, updates netdev and hardware state, then writes the MAC through `atlx_set_mac_addr()`. `atlx_check_for_link()` reads `MII_BMSR` twice under the adapter lock, marks carrier down immediately if link is absent, and schedules `link_chg_task` for out-of-interrupt handling.

`atlx_set_multi()` reads `REG_MAC_CTRL`, applies promiscuous/all-multicast bits, clears the two-register multicast hash table, then hashes each multicast address through `atlx_hash_mc_addr()` and `atlx_hash_set()`. The IRQ helpers write `REG_IMR` and flush the register; disabling also synchronizes the IRQ line. VLAN helpers keep TX and RX VLAN acceleration flags in lockstep and toggle `MAC_CTRL_RMV_VLAN`.

## Dependencies

The file includes Linux device, errno, etherdevice, netdevice, socket, spinlock, string, types, and workqueue headers plus `atlx.h`. It relies on functions and types not defined here, such as `atlx_mii_ioctl()`, `atlx_read_phy_reg()`, `atlx_check_link()`, `atlx_hash_mc_addr()`, and adapter fields including `lock`, `pdev`, `hw`, `netdev`, `int_enabled`, `phy_timer_pending`, and work items.

## Integration points

Because this file is meant to be textually included by a concrete driver, its helpers are not exported symbols. It integrates with netdevice operations, workqueues, interrupt setup, multicast filtering, and ethtool/netdev feature negotiation of the including Attansic driver. It shares register and PHY definitions from `atlx.h`.

## Risks

The include-like `.c` pattern is fragile: helper names, static prototypes, and assumed adapter/hardware structures must match the including driver exactly. The prototypes at the top reference `struct atl1_hw`, while most helper bodies use `struct atlx_hw`; this only works if the including context provides compatible names. There are FIXME comments around interrupt disabling in VLAN mode, indicating uncertain locking or interrupt sequencing. Link handling schedules work unconditionally after a link check, so the including driver must ensure workqueue lifetime is safe during shutdown.

## Test/build signals

This file is validated only through the concrete driver translation units that include it. Signals include clean compilation of those drivers, successful multicast filtering tests, VLAN feature toggling through `ethtool -K`, MII ioctl behavior, MAC address changes while down, link-change messages, and absence of IRQ synchronization warnings during open/close or feature changes.
