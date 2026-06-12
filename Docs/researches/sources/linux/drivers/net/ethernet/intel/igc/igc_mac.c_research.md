# Research: sources/linux/drivers/net/ethernet/intel/igc/igc_mac.c

## Purpose
`igc_mac.c` implements common MAC-level operations for PCIe master disable, receive address programming, link setup, flow-control negotiation, hardware counter clearing, speed/duplex reporting, semaphore release, manageability pass-through, and multicast table programming.

## Important APIs/Data Structures
Exported functions include `igc_disable_pcie_master()`, `igc_init_rx_addrs()`, `igc_setup_link()`, `igc_force_mac_fc()`, `igc_clear_hw_cntrs_base()`, `igc_rar_set()`, `igc_check_for_copper_link()`, `igc_config_collision_dist()`, `igc_config_fc_after_link_up()`, `igc_get_auto_rd_done()`, `igc_get_speed_and_duplex_copper()`, `igc_put_hw_semaphore()`, `igc_enable_mng_pass_thru()`, and `igc_update_mc_addr_list()`.

Important data flows use `struct igc_hw`, especially `hw->mac`, `hw->fc`, `hw->phy`, `hw->nvm`, and operation tables. Static helpers are `igc_set_fc_watermarks()` and `igc_hash_mc_addr()`.

## Control Flow
Link setup checks whether reset is blocked, defaults flow control to full pause when requested mode is default, calls the hardware-specific physical interface setup operation, writes pause frame registers, and sets flow-control watermarks. Copper link checking avoids PHY access unless `mac->get_link_status` is set, verifies link through PHY, clears the flag on link up, checks downshift, configures collision distance, negotiates flow control, and updates LTR thresholds.

Flow-control negotiation reads PHY autonegotiation advertisement and link-partner ability registers, resolves pause/asymmetric pause combinations, disables flow control for half duplex, then calls `igc_force_mac_fc()` to program `IGC_CTRL_TFCE/RFCE`. Multicast programming hashes packed multicast MAC addresses into `mta_shadow`, then writes the whole MTA table.

## Dependencies
The file includes Linux PCI and delay headers, plus `igc_mac.h` and `igc_hw.h`. It depends on register access macros, PHY helpers (`igc_check_reset_block`, `igc_phy_has_link`, `igc_check_downshift`), `igc_set_ltr_i225()`, MAC/PHY operation tables, and constants from `igc_defines.h`.

## Integration Points
These functions are used by hardware initialization, link maintenance, ethtool pause/link operations, multicast address synchronization, diagnostics, and i225 SW/FW semaphore release. `igc_rar_set()` is often assigned into `hw->mac.ops.rar_set`; `igc_get_speed_and_duplex_copper()` is used by link and LTR code.

## Risks
Incorrect flow-control resolution can cause packet loss or unexpected pause behavior. Register write ordering matters in `igc_rar_set()`, which flushes to avoid combined writes. `igc_check_for_copper_link()` overwrites earlier PHY errors with the result from `igc_set_ltr_i225()` at exit, so care is needed if changing error propagation. Multicast hashing depends on `mta_reg_count` being valid and nonzero.

## Test/Build Signals
Build signals include successful linkage with PHY/NVM helpers and operation-table signatures. Runtime signals include stable link establishment, accurate speed/duplex reporting for 10/100/1000/2500, correct pause settings through ethtool, receive filtering after multicast list updates, successful PCIe master disable during reset, and no semaphore or LTR error logs.
