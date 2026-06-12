# Research: sources/linux/drivers/net/ethernet/intel/igb/igb_ethtool.c

## Purpose

`igb_ethtool.c` implements the igb driver's ethtool interface. It exposes link settings, pause parameters, debug message level, register dumps, EEPROM access, ring sizing, diagnostics, Wake-on-LAN, LED identification, interrupt coalescing, statistics, timestamp capabilities, RX flow classification, RSS hash/indirection control, EEE, SFP module EEPROM, channel count, and private flags.

## Important APIs/Data Structures

- `struct igb_stats` describes named stat fields by size and offset, backed by `igb_gstrings_stats` and `igb_gstrings_net_stats`.
- Diagnostic names are indexed by `enum igb_diagnostics_results`.
- `struct igb_reg_test` and per-MAC test arrays define register self-test sequences and masks.
- The public entry point `igb_set_ethtool_ops` assigns the static `igb_ethtool_ops` table to `netdev->ethtool_ops`.
- Driver-visible helpers `igb_add_filter`, `igb_erase_filter`, and `igb_write_rss_indir_tbl` are non-static integration points used beyond ethtool.

## Control Flow

- Link settings get path reads `E1000_STATUS`, media type, SFP flags, flow-control mode, and PHY MDI-X state, then converts legacy supported/advertising masks to link-mode bitmaps.
- Link settings set path validates reset-block and MDI constraints, serializes with `__IGB_RESETTING`, updates autoneg or forced speed/duplex, then resets or cycles the interface.
- EEPROM get/set maps byte offsets to word ranges, performs endian conversion, calls `hw->nvm.ops.read/write`, updates checksum on writes, and refreshes firmware version.
- Ring parameter changes validate bounds, serialize reset, allocate temporary rings, set up replacement resources, then swap rings around a down/up cycle if needed.
- Offline diagnostics close or reset the device, run link/register/EEPROM/interrupt/loopback tests, restore link settings, and reopen if necessary; online diagnostics only run link test and mark other tests passed.
- RX NFC insertion validates flow spec shape, allocates an `igb_nfc_filter`, programs etype/MAC/VLAN hardware resources under `nfc_lock`, then stores the rule sorted by location.
- RSS and channel setters validate requested queue indices/counts and then write the RETA or reinitialize queues.

## Dependencies

- Includes Linux ethtool, netdevice, PCI, delay, interrupt, MDIO, highmem, runtime PM, slab, and vmalloc headers.
- Includes `igb.h`, bringing adapter/ring/filter definitions and internal driver prototypes.
- Uses NVM, PHY, MAC, EEE, PTP, RSS, register, and filter constants from the igb hardware headers.
- Calls many functions implemented outside this file, including `igb_down`, `igb_up`, `igb_reset`, `igb_reinit_locked`, `igb_setup_*_resources`, `igb_configure_*_ring`, `igb_alloc_rx_buffers`, `igb_xmit_frame_ring`, `igb_has_link`, PTP helpers, EEE helpers, and MAC steering helpers.

## Integration Points

- `igb_set_ethtool_ops` is called by main netdev setup to connect user-space `ethtool` commands to this file.
- NVM operations integrate with `e1000_nvm.c`; PHY/I2C operations integrate with `e1000_phy.c`; register constants integrate with `e1000_regs.h`.
- The self-test path temporarily manipulates interrupt handlers, descriptor rings, PHY loopback state, MAC loopback state, and device reset state.
- NFC helpers share state with traffic classification and MAC steering code through `adapter->nfc_filter_list`, `adapter->etype_bitmap`, and `adapter->mac_table`.

## Risks

- This file writes many hardware registers directly from user-triggered ethtool operations; validation and reset serialization are critical.
- Offline self-tests intentionally disrupt traffic and device state. Incorrect cleanup can leave loopback, interrupts, rings, PHY autoneg, or MAC settings altered.
- EEPROM writes can permanently alter device NVM; magic validation, flashless checks, checksum update, and byte/word alignment logic are important safety barriers.
- RX NFC programming has multi-resource rollback requirements: etype, MAC steering, and VLAN priority state must stay synchronized with the software hlist.
- Some visible code snippets show truncation-like or malformed-looking duplication in this subset around ring setup; a full compile is needed to confirm actual syntax integrity.

## Test/Build Signals

- Build signals include the ethtool ops table matching the kernel's current `struct ethtool_ops` signatures and all helper symbols resolving.
- Runtime smoke tests: `ethtool -i`, `-k/-c/-g/-l/-x`, stats output, link mode get/set, RSS table get/set, EEE get/set, SFP module EEPROM reads, and WoL get/set where supported.
- Destructive/hardware tests: ethtool offline self-test, EEPROM write with checksum validation, interrupt test, and loopback test on supported hardware.
