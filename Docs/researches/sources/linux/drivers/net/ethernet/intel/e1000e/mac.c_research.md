# Research: sources/linux/drivers/net/ethernet/intel/e1000e/mac.c

## Purpose

`mac.c` provides generic MAC-level helper routines shared by e1000e device families. It covers PCIe bus discovery, LAN ID selection, receive address and multicast filter programming, hardware counter clearing, copper/fiber/serdes link checks, flow-control negotiation and forcing, semaphore acquisition, LED setup/blink/on/off behavior, PCIe master/no-snoop handling, and adaptive interframe spacing.

## Important APIs and Data Structures

- Bus and identity helpers: `e1000e_get_bus_info_pcie`, `e1000_set_lan_id_multi_port_pcie`, and `e1000_set_lan_id_single_port`.
- Address/filter helpers: `e1000_clear_vfta_generic`, `e1000_write_vfta_generic`, `e1000e_init_rx_addrs`, `e1000_check_alt_mac_addr_generic`, `e1000e_rar_get_count_generic`, `e1000e_rar_set_generic`, and `e1000e_update_mc_addr_list_generic`.
- Link helpers: `e1000e_check_for_copper_link`, `e1000e_check_for_fiber_link`, `e1000e_check_for_serdes_link`, `e1000e_setup_link_generic`, `e1000e_setup_fiber_serdes_link`, and speed/duplex readers.
- Flow-control helpers: `e1000_set_default_fc_generic`, `e1000_commit_fc_settings_generic`, `e1000e_set_fc_watermarks`, `e1000e_force_mac_fc`, and `e1000e_config_fc_after_link_up`.
- Hardware utility helpers: `e1000e_get_hw_semaphore`, `e1000e_put_hw_semaphore`, `e1000e_get_auto_rd_done`, `e1000e_disable_pcie_master`, `e1000e_set_pcie_no_snoop`, `e1000e_reset_adaptive`, and `e1000e_update_adaptive`.
- LED helpers: `e1000e_valid_led_default`, `e1000e_id_led_init_generic`, `e1000e_setup_led_generic`, `e1000e_cleanup_led_generic`, `e1000e_blink_led_generic`, `e1000e_led_on_generic`, and `e1000e_led_off_generic`.

## Control Flow

Generic setup starts with bus discovery and operation-specific LAN ID selection. Receive initialization programs RAR[0] from `hw->mac.addr`, clears remaining receive address registers, and can override RAR[0] with an alternate NVM MAC address when valid.

Multicast updates clear the software MTA shadow, hash each multicast address according to `mc_filter_type` and table size, set shadow bits, then write the entire MTA table to hardware with optional RT-friendly flushing.

Copper link checking is gated by `mac->get_link_status`; if PHY link is up, the code checks downshift, configures collision distance, and resolves flow control after link-up. Fiber and serdes paths inspect `CTRL`, `STATUS`, `RXCW`, and `TXCW`; when autonegotiation fails but signal/data is present, they force link and flow control, then re-enable autonegotiation if ordered sets return.

Flow-control setup reads NVM defaults when requested mode is default, saves requested/current mode, delegates physical-interface setup, initializes flow-control address/type/timer registers, and writes watermarks. After link-up, copper and serdes code resolves local and link-partner pause/asymmetric bits and then programs MAC `CTRL` flow-control bits.

## Dependencies

The file includes `<linux/bitfield.h>` and `e1000.h`. It depends on Linux PCIe capability helpers, Ethernet address helpers, register macros, PHY access helpers, NVM access helpers, timing primitives, and driver structures such as `struct e1000_hw`, `struct e1000_mac_info`, `struct e1000_bus_info`, and flow-control fields in `hw->fc`.

## Integration Points

- Family-specific files, including `ich8lan.c`, install these helpers in `struct e1000_mac_operations`.
- Generic helpers call back through `hw->mac.ops` and `hw->phy.ops`, so they integrate with device-specific RAR setters, physical-interface setup, reset-block checks, and link-info readers.
- NVM access is used for default flow-control settings, alternate MAC address lookup, and LED defaults.
- Register programming affects driver-visible networking features: VLAN filters, multicast filtering, receive address registers, pause-frame behavior, link state, LEDs, PCIe master access, and adaptive IFS.

## Risks

- Flow-control negotiation has many media-specific cases; a wrong pause/asymmetric resolution can cause packet loss, stalls, or unexpected pause frame behavior.
- RAR programming writes low and high halves separately with flushes to avoid bridge write combining; removing ordering can break address programming.
- Multicast hashing depends on `mta_reg_count` and `mc_filter_type`; incorrect initialization by a caller yields wrong multicast filtering.
- Hardware semaphore acquisition uses timeouts based on NVM size; incorrect timeout assumptions can break NVM/PHY access.
- Link-check routines intentionally preserve `get_link_status` when link is not ready; mishandling this flag can stop future link checks.

## Test and Build Signals

- Build signal is clean compilation against `mac.h` declarations and all operation-table assignments in device-specific files.
- Runtime signals include correct MAC address programming, multicast reception, VLAN filter behavior, link-up detection on copper/fiber/serdes, expected pause-frame configuration, working LED identify/blink operations, and successful PCIe master disable on reset.
- Useful tests include forced and autonegotiated copper speeds, half-duplex flow-control suppression, serdes/fiber autoneg failure recovery, multicast-list updates, alternate MAC address NVM scenarios, and adaptive IFS counter updates.
