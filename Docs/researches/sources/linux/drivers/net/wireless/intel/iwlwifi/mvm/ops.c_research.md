# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/mvm/ops.c

## Purpose
This file is the MVM op-mode entry point. It registers the iwlmvm module, wires transport op-mode callbacks, configures NIC hardware, starts and stops the MVM instance, dispatches firmware RX notifications, manages async notification workers, handles rfkill and firmware errors, controls software queue flow, and exposes firmware command-name tables for diagnostics.

## Important APIs/Data Structures
Key visible state includes `iwlmvm_mod_params`, `iwl_mvm_groups`, `iwl_mvm_groups_size`, `iwl_mvm_update_link_smps`, `iwl_mvm_rx_mq`, `iwl_mvm_stop_device`, and `iwl_mvm_get_csme_conn_info`. The main op-mode callback tables are `iwl_mvm_ops` and `iwl_mvm_ops_mq`, both built from `IWL_MVM_COMMON_OPS`.

Important internal types are `struct iwl_rx_handlers`, `enum iwl_rx_handler_context`, and `struct iwl_async_handler_entry`. Static arrays map firmware notifications to handlers and command IDs to debug names across legacy, system, MAC configuration, PHY, data path, statistics, debug, scan, location, protocol offload, regulatory/NVM, and BT coexistence groups.

## Control Flow
Module initialization registers rate control and the `"iwlmvm"` op-mode; module exit deregisters both. `iwl_mvm_nic_config` programs device CSR and PRPH settings from firmware PHY configuration and hardware revision, with older-family special handling.

Startup allocates and initializes `struct iwl_mvm`, configures transport callbacks, notification wait state, PHY DB, scan command memory, internal stations, thermal management, RX statistics storage, FTM smoothing, time sync, MEI integration, NVM acquisition, and post-NVM mac80211 registration. Error paths unwind thermal, MEI, firmware runtime, PHY DB, scan command memory, transport op-mode state, and mac80211 hardware allocation.

RX dispatch has fast paths for MPDU and PHY packets. Other notifications go through `iwl_mvm_rx_common`, which records debug time points, notifies waiters, validates minimum payload size, and either calls the handler synchronously or steals the RX page into an async handler entry. Async entries run in regular work or wiphy work depending on their required locking context.

Queue callbacks translate transport queue full/not-full events into mac80211 queue or TXQ state changes. RF-kill and CT-kill callbacks update MVM status bits and wiphy rfkill state. Firmware errors abort waits, collect debug state, mark restart requested, and optionally trigger mac80211 hardware restart.

Shutdown unregisters from MEI and mac80211, exits LEDs and thermal, frees scan/mcast/error buffers, removes PTP, leaves transport op-mode, frees PHY DB, NVM/MEI/CSME/temp NVM data, NVM sections, ACS survey, TCM work, firmware runtime, mutex state, and mac80211 hardware.

## Dependencies
The file depends on Linux module, RTNL, vmalloc, mac80211, iwlwifi op-mode and transport APIs, firmware notification wait, firmware image/runtime/debug APIs, PHY DB, NVM utilities, CSR/PRPH register access, rate scaling, scan/time-event/time-sync APIs, ACPI/UEFI helpers, MEI integration, PTP, thermal, LEDs, and many handler functions declared in `mvm.h`.

## Integration Points
The transport calls the op-mode callbacks for RX, RSS RX, queue state, rfkill, skb cleanup, NIC errors, dump collection, software reset, NIC configuration, start, stop, time points, and powered-off events. `mvm.h` declares the functions used by other MVM files. The RX handler table integrates notifications from power, NVM/regulatory, RFI, scan, time events, statistics, RX/TX, thermal, FTM, BT coexistence, and MAC context code.

## Risks
This file coordinates many lifetimes, so partial-start error unwinding and stop ordering are high risk. RX async handling steals RX pages and later frees them, so queueing failures or wrong handler context can leak memory or violate locking expectations. Firmware command and notification versioning is spread across handler tables and command names. Queue full/not-full handling depends on station and TXQ mappings being valid under RCU. Restart decisions differ by firmware image, hardware generation, debug collection state, and registration state.

## Test/Build Signals
Build signals include successful module compilation and exported command-name arrays. Runtime signals include op-mode registration, rate control registration, startup with NVM and MEI owner scenarios, clean startup failure unwind, RX notification dispatch for sync and async handlers, queue full/not-full recovery, rfkill and CT-kill behavior, firmware assert restart handling, PTP removal during stop, and clean module unload without workqueue or RCU warnings.
