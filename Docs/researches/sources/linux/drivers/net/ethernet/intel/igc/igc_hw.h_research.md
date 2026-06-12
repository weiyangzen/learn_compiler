# Research: sources/linux/drivers/net/ethernet/intel/igc/igc_hw.h

## Purpose
`igc_hw.h` defines the core hardware abstraction for the igc driver. It names supported PCI device IDs, declares operation tables, hardware state containers, flow-control state, PHY/NVM/MAC metadata, bus information, and hardware statistics.

## Important APIs/Data Structures
Key function-pointer tables are `struct igc_mac_operations`, `struct igc_nvm_operations`, and `struct igc_phy_operations`. They define reset/init/link, RAR programming, speed/duplex query, SW/FW semaphore, NVM acquire/read/write/update/validate, and PHY register operations.

Core data structures include `struct igc_hw`, which groups MMIO address, MAC, flow control, NVM, PHY, bus, device-specific flags, and PCI IDs; `struct igc_mac_info`; `struct igc_nvm_info`; `struct igc_phy_info`; `struct igc_fc_info`; and `struct igc_hw_stats`. Enums define MAC type, media type, NVM type, and flow-control mode. The header also declares `igc_get_hw_dev()` and `hw_dbg()`.

## Control Flow
There is no executable control flow, but the file defines dispatch paths. Implementation files invoke `hw->mac.ops.*`, `hw->nvm.ops.*`, and `hw->phy.ops.*` so initialization can bind device-specific implementations while common code remains generic.

## Dependencies
It includes Linux type, Ethernet, and netdevice headers, then igc local headers: `igc_regs.h`, `igc_defines.h`, `igc_mac.h`, `igc_phy.h`, `igc_nvm.h`, `igc_i225.h`, and `igc_base.h`. The include graph is mutually aware; `igc_mac.h` also includes `igc_hw.h`, so the guarded definitions are important.

## Integration Points
`struct igc_hw` is embedded in the adapter and passed throughout MAC, PHY, NVM, ethtool, diagnostics, and LED/control paths. Its operation tables are initialized by device-specific setup and then consumed by common logic such as link setup, flow-control negotiation, NVM self-test, and ethtool EEPROM access.

## Risks
Because this header defines shared ABI within the driver, field layout or operation signature changes have broad impact. Null operation pointers are a risk in paths like diagnostics or ethtool EEPROM access if hardware initialization did not populate them for a no-flash configuration. Statistics fields must stay synchronized with ethtool stat tables and update routines.

## Test/Build Signals
Build signals include successful compilation of all igc files using the shared structures and operation signatures. Runtime signals include successful device probe, correct device ID matching, link setup, NVM access, PHY reads, stats reporting, and debug logging through `hw_dbg()`.
