# Research: sources/linux/drivers/net/ethernet/intel/igc/igc_base.c

## Purpose
This file provides base hardware operations for Intel I225/I226-class `igc` devices. It implements hardware reset, NVM parameter discovery, copper link setup, MAC and PHY operation initialization, invariant discovery from PCI device IDs, PHY semaphore wrappers, base hardware initialization, PHY power-down, an Rx FIFO flush workaround, device-id classifiers, and the `igc_base_info` operation bundle.

## Important APIs/Data Structures
The exported symbols are `igc_power_down_phy_copper_base`, `igc_rx_fifo_flush_base`, `igc_is_device_id_i225`, `igc_is_device_id_i226`, and `igc_base_info`. Static callbacks include `igc_reset_hw_base`, `igc_init_nvm_params_base`, `igc_setup_copper_link_base`, `igc_init_mac_params_base`, `igc_init_phy_params_base`, `igc_get_invariants_base`, `igc_acquire_phy_base`, `igc_release_phy_base`, and `igc_init_hw_base`.

Important structures are `struct igc_hw`, `struct igc_mac_info`, `struct igc_phy_info`, `struct igc_nvm_info`, `struct igc_dev_spec_base`, `struct igc_mac_operations`, `struct igc_phy_operations`, and `struct igc_info`.

## Control Flow
`igc_get_invariants_base` classifies supported device IDs as `igc_i225`, sets copper media, initializes MAC operations, initializes generic and I225-specific NVM parameters, and resets/identifies the PHY. `igc_init_mac_params_base` sets receive address/multicast counts, installs reset and semaphore callbacks, marks the I225 semaphore workaround, and installs copper link setup. `igc_init_phy_params_base` sets autoneg/reset defaults, reads the LAN function from `STATUS`, resets the PHY, reads PHY ID, and checks copper link.

Hardware reset disables PCIe master activity, masks interrupts, disables Rx and configures Tx, waits, asserts global MAC reset, waits for auto-read completion, masks/clears interrupts again, and returns the auto-read result. Hardware init programs receive addresses, clears multicast and unicast hash tables, sets up link/flow control, and clears counters. The Rx FIFO flush workaround disables IPv6 extension parsing, conditionally disables Rx queues when manageability traffic is enabled, rejects incoming packets briefly, restores queue/control state, and clears receive-error counters.

## Dependencies
The file depends on `igc_hw.h`, `igc_i225.h`, `igc_mac.h`, `igc_base.h`, and `igc.h`, plus Linux delay APIs. It calls lower-level helpers such as `igc_disable_pcie_master`, `igc_get_auto_rd_done`, `igc_setup_copper_link`, `igc_acquire_swfw_sync_i225`, `igc_release_swfw_sync_i225`, `igc_init_nvm_params_i225`, `igc_get_phy_id`, `igc_check_for_copper_link`, `igc_init_rx_addrs`, `igc_setup_link`, `igc_clear_hw_cntrs_base`, `igc_enable_mng_pass_thru`, `igc_check_reset_block`, and PHY register operations.

## Integration Points
Higher-level probe code selects `igc_base_info` to obtain invariant discovery and base MAC/PHY operation tables. Reset and init callbacks are invoked through hardware operation tables during device bring-up and recovery. Power-down and FIFO flush helpers are called by main driver paths around shutdown, unload, or Rx enable/manageability workarounds. Device-id classifier helpers are available to feature-specific code that needs I225/I226 distinctions.

## Risks
Reset ordering is hardware-sensitive; failing to disable PCIe master or mask interrupts can leave bus or interrupt state inconsistent. NVM parameter discovery treats all-ones EECD as `-ENXIO` and caps size, so bad reads affect NVM access. PHY reset is used to recover firmware page-select state, but failure blocks invariant setup. The Rx FIFO flush temporarily changes queue and receive control registers; restore ordering must be exact or traffic can stop. Device-id classification currently sets all listed I225/I226-like IDs to `igc_i225`, so feature differences must be handled elsewhere.

## Test/Build Signals
Build signals include successful linkage with `igc_mac`, `igc_i225`, `igc_nvm`, and `igc_phy` helpers. Runtime signals include successful probe on supported I225/I226 IDs, hardware reset without PCIe master timeout, NVM size detection, PHY ID read, copper link setup, Rx/Tx after FIFO flush, and correct behavior for blank-NVM device IDs.
