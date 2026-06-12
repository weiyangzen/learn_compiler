# Research: sources/linux/drivers/net/ethernet/microchip/lan743x_ethtool.c

## Purpose

This file implements ethtool support for the LAN743x PCIe Ethernet driver. It provides driver info, message level control, EEPROM/OTP access, hardware and software statistics, private flags, RSS hash configuration, timestamping capabilities, EEE/link settings through phylink, Wake-on-LAN settings, pause parameters, and register dumps.

## Important APIs/Data Structures

- `lan743x_ethtool_ops` is the exported ethtool operation table consumed by the main driver.
- EEPROM/OTP helpers cover classic and PCI11x1x "HS" register blocks: `lan743x_otp_read/write()`, `lan743x_eeprom_read/write()`, `lan743x_hs_otp_read/write()`, and `lan743x_hs_eeprom_read/write()`.
- `lan743x_hs_syslock_acquire()` and `lan743x_hs_syslock_release()` serialize access to Hearthstone Ethernet subsystem registers.
- Counter string arrays and address arrays define the statistics ABI for `ETH_SS_STATS`.
- RSS helpers expose a 40-byte Toeplitz key and 128-entry indirection table backed by `RFE_HASH_KEY()` and `RFE_INDX()` registers.
- Register dump helpers collect common Ethernet registers and optional SGMII MMD registers.

## Control Flow

EEPROM/OTP ethtool reads choose OTP versus EEPROM based on `LAN743X_ADAPTER_FLAG_OTP`, then choose classic or HS access based on `adapter->is_pci11x1x`. Writes additionally require ethtool magic values, with a separate magic for OTP because it is one-time programmable.

HS nonvolatile accesses repeatedly acquire the Ethernet system lock, issue per-byte commands, poll for command completion, and release the lock. Classic accesses poll busy/timeout bits directly.

Statistics reporting first copies string names for hardware RX counters, software RX queue frame counters, hardware TX/EEE counters, and PCI11x1x TX queue counters. The value path reads the matching CSR registers and adapter queue counters in the same order.

RSS get/set packs and unpacks groups of four indirection entries or key bytes into 32-bit registers. Link, EEE, nway reset, WOL, and pause operations mostly delegate policy to phylink or adapter WOL state.

## Dependencies

The file depends on `lan743x_main.h` for adapter state, CSR accessors, register definitions, RSS/stat register macros, phylink pointer, WOL state, and SGMII access. It also depends on Linux ethtool, netdevice, PCI, PHY/phylink, timestamping, iopoll, and scheduler delay APIs.

## Integration Points

- Main probe assigns `adapter->netdev->ethtool_ops = &lan743x_ethtool_ops`.
- EEPROM/OTP and HS system-lock helpers share CSR access with the main driver.
- Timestamp reporting uses `adapter->ptp.ptp_clock`.
- EEE, link settings, nway reset, pause, and PHY WOL flow through `adapter->phylink`.
- Register dumps use enums from `lan743x_ethtool.h` and register macros from `lan743x_main.h`.

## Risks

- OTP writes are irreversible; the code gates them by magic value but still exposes the path through ethtool.
- HS access error paths must release the system lock; several loops return directly on lock-acquire failure after a previous release, while command failures jump to shared power-down paths.
- Private flags setter assigns `adapter->flags = flags`, so additional future flags would need validation to avoid unintended state changes.
- Statistics string order and value order must remain exactly aligned.
- RSS setters do not visibly validate indirection entries against RX queue count in this file.

## Test/Build Signals

Build signals include `lan743x_ethtool_ops` resolving in the main driver and all register enum sizes matching dump lengths. Runtime checks include `ethtool -i`, `-S`, `-x/-X`, `--show-eee/--set-eee`, `-k` timestamp info, EEPROM/OTP read length bounds, WOL option setting under `CONFIG_PM`, and register dump length changes when SGMII is enabled.
