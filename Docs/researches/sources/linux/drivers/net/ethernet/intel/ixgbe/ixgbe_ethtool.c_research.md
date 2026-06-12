# Research: sources/linux/drivers/net/ethernet/intel/ixgbe/ixgbe_ethtool.c

## Purpose

`ixgbe_ethtool.c` implements the ixgbe driver's ethtool interface. It exposes driver information, registers, EEPROM access, ring sizing, statistics, diagnostics, Wake-on-LAN, LED identify, coalescing, flow director rules, RSS configuration, timestamp capabilities, channel counts, module EEPROM reads, EEE, private flags, and link settings to userspace.

The file supports both the common ixgbe device family and an E610-specific ethtool table. The E610 variant mostly reuses generic callbacks but swaps in firmware-aware pause handling, Wake-on-LAN behavior, and LED identify.

## Important APIs/Data Structures

- `struct ixgbe_stats` and `ixgbe_gstrings_stats[]` describe named global stats, whether they come from `struct rtnl_link_stats64` or `struct ixgbe_adapter`, and their offsets/sizes.
- `ixgbe_gstrings_test[]` and `ixgbe_priv_flags_strings[]` define self-test and private-flag names exported to ethtool string sets.
- Link settings callbacks: `ixgbe_get_link_ksettings()` and `ixgbe_set_link_ksettings()` translate ixgbe speed/media/autoneg state to ethtool link-mode bitmaps and back.
- Pause callbacks: `ixgbe_get_pauseparam()`, `ixgbe_set_pauseparam()`, and `ixgbe_set_pauseparam_e610()` translate user pause settings into `struct ixgbe_fc_info`.
- Register/EEPROM callbacks: `ixgbe_get_regs()`, `ixgbe_get_eeprom()`, and `ixgbe_set_eeprom()` expose hardware registers and EEPROM contents through `hw->eeprom.ops`.
- Diagnostics: `ixgbe_diag_test()`, register test tables, interrupt test, EEPROM checksum test, and loopback helpers implement online/offline tests.
- Flow steering/RSS APIs: `ixgbe_get_rxnfc()`, `ixgbe_set_rxnfc()`, `ixgbe_add_ethtool_fdir_entry()`, `ixgbe_set_rxfh()`, and RSS field callbacks manage Flow Director filters and RSS indirection/hash settings.
- Operation tables: `ixgbe_ethtool_ops`, `ixgbe_ethtool_ops_e610`, and `ixgbe_set_ethtool_ops()`.

## Control Flow

Userspace enters through `netdev->ethtool_ops`. `ixgbe_set_ethtool_ops()` chooses the E610-specific table only when `adapter->hw.mac.type == ixgbe_mac_e610`; otherwise it installs the generic table.

Link read flow asks `hw->mac.ops.get_link_capabilities()` for supported ixgbe speeds, maps them to ethtool supported and advertising bitsets, derives port type from PHY/SFP/media state, adds pause advertisement, and reports current speed/duplex only when carrier is up. Link write flow validates requested advertising against supported modes, converts ethtool modes back into ixgbe speed flags, serializes against SFP initialization with `__IXGBE_IN_SFP_INIT`, calls `hw->mac.ops.setup_link()`, and restores the old setting on failure.

Ring resizing clamps and aligns requested descriptor counts. If the device is down, counts are updated in-place. If running, the function takes the reset state bit, brings the adapter down, allocates temporary rings, sets up new resources before freeing old resources, copies successful ring state back, brings the adapter up, and clears the reset bit.

Diagnostics split online from offline behavior. Online tests only check link. Offline tests reject active SR-IOV VFs, optionally close the device, run link, register, EEPROM, interrupt, and loopback tests with resets between phases, then reopen or leave the laser disabled according to the original state.

Flow Director insertion validates queue/VF targets, flow types, masks, and table location. It enforces a single mask per port, programs the hardware mask/filter, then updates the sorted software list under `fdir_perfect_lock`. Deletion removes from hardware and the software list under the same lock.

## Dependencies

- Includes Linux ethtool, netdevice, PCI, interrupt, slab, vmalloc, highmem, and uaccess APIs.
- Includes local `ixgbe.h` and `ixgbe_phy.h` for adapter, hardware, ring, flow director, RSS, reset, and PHY definitions.
- Calls many shared ixgbe helpers: reset/reinit, open/close, stats update, descriptor resource setup/free, Tx/Rx ring configuration, RSS table/key storage, Flow Director programming, interrupt scheme setup, and feature change notification.
- E610-specific integration uses helpers declared elsewhere, including `ixgbe_aci_set_port_id_led()` and flash-data based firmware version refresh through `ixgbe_refresh_fw_version()`.
- Conditional `IXGBE_FCOE` stat and channel behavior integrates with the FCoE subsystem when compiled.

## Integration Points

- The ethtool operation tables are assigned directly to `netdev->ethtool_ops`, making this file the userspace control surface for the driver.
- Link settings integrate with `hw->mac.ops.get_link_capabilities()` and `hw->mac.ops.setup_link()`, so hardware-family-specific behavior is delegated through operation tables.
- EEPROM reads/writes integrate with `hw->eeprom.ops`; for E610 those ops are ACI-backed.
- E610's ethtool table overrides `.set_wol`, `.set_pauseparam`, and `.set_phys_id` to use E610-compatible behavior while keeping most common callbacks.
- Statistics integrate adapter counters, netdev counters, per-ring counters protected by `u64_stats_fetch_*`, and packet-buffer pause counters into a single exported array.
- Channel count changes feed back into `ixgbe_setup_tc()`, RSS/FDIR ring feature limits, and optional FCoE queue limits.

## Risks

- Register dumps read many hardware registers directly. Some register reads may be device-generation-specific; E610 is grouped with 82599-style behavior in several places.
- `ixgbe_set_eeprom()` assumes `hw->eeprom.ops.write_buffer()` and `update_checksum()` are available. That matters for hardware variants whose EEPROM operation table does not provide write support.
- Ring resizing while running is careful but high risk: allocation, device down/up, XDP rings, and copied ring state must remain consistent across partial failures.
- Flow Director supports only one mask per port and returns generic `-EINVAL` for several programming failures, which can obscure whether validation, mask mismatch, or hardware programming failed.
- `ixgbe_set_pauseparam_e610()` rejects disabling pause autonegotiation, which is intentional for this hardware but can surprise users expecting generic ethtool semantics.
- FCoE stats and channel limits are compile-time conditional; mismatched expectations between userspace tooling and kernel config can change exported stat counts.

## Test/Build Signals

- Build signals include successful compilation against current ethtool callback signatures, especially `struct ethtool_rxfh_param`, `struct kernel_ethtool_ringparam`, `struct kernel_ethtool_coalesce`, and `struct kernel_ethtool_ts_info`.
- Runtime smoke tests include `ethtool -i`, `ethtool -k`, `ethtool -S`, `ethtool -g/-G`, `ethtool -c/-C`, `ethtool -l/-L`, `ethtool -x/-X`, `ethtool -n/-N`, and link mode reads/writes.
- Offline diagnostics should be tested only on non-production links because they reset and reconfigure the adapter.
- E610-specific signals include working LED identify via ACI, pause setting behavior that preserves autonegotiation, and Wake-on-LAN behavior through the E610 ACPI path for unicast/multicast/broadcast wake filters.
- Flow Director tests should include insert, replace, delete, list-all, invalid location, unsupported flow type, queue/VF target validation, and mask mismatch cases.
