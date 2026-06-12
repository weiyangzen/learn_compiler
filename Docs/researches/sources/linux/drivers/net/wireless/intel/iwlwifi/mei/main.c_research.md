# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/mei/main.c

## Purpose
This file implements the Intel wireless MEI/CSME SAP transport driver. It binds to the MEI WLAN client, allocates DMA shared memory, performs the SAP startup handshake, moves SAP notification/data records through cyclic shared-memory queues, and exports iwlwifi-facing state hooks for ownership, NVM retrieval, PLDR, rfkill, association, country/SAR, NIC identity, netdev registration, and driver registration.

## Important APIs/data structures
Key driver state is `struct iwl_mei`, containing wait queues, shared memory pointers, RCU filters, ownership flags, work items, sequence counters, and debugfs state. `struct iwl_mei_cache` stores iwlwifi-provided state while the MEI device may be absent. Shared queues are described by `iwl_sap_shared_mem_ctrl_blk`, `iwl_sap_dir`, and `iwl_sap_q_ctrl_blk`. Exported APIs include `iwl_mei_is_connected()`, `iwl_mei_get_nvm()`, `iwl_mei_pldr_req()`, `iwl_mei_get_ownership()`, `iwl_mei_alive_notif()`, `iwl_mei_host_associated()`, `iwl_mei_host_disassociated()`, `iwl_mei_set_rfkill_state()`, `iwl_mei_set_nic_info()`, `iwl_mei_set_country_code()`, `iwl_mei_set_power_limit()`, `iwl_mei_set_netdev()`, `iwl_mei_device_state()`, and registration lifecycle helpers.

## Control flow
`iwl_mei_probe()` allocates `struct iwl_mei`, maps SAP shared memory, initializes queue layout, enables MEI callbacks, registers debugfs, sends `SAP_ME_MSG_START`, and publishes the global MEI device. `iwl_mei_rx()` dispatches MEI messages to startup confirmation or shared-area processing. Shared-area processing drains ME-to-host notification queues into SAP command handlers and drains data queues into skbs queued for `dev_queue_xmit()`. Host-to-ME SAP messages are written to ring buffers, then signaled by `SAP_ME_MSG_CHECK_SHARED_AREA` with throttling. Removal sends `HOST_GOES_DOWN`, waits briefly for CSME to consume queued data, clears connected state under the data lock, disables MEI, cancels workers, wakes waiters, frees RCU/filter/NVM/shared memory state, and removes debugfs.

## Dependencies
The file depends on Linux MEI client bus APIs, netdevice/RX handler APIs, RCU, rtnl locking, debugfs, workqueues, wait queues, skbuff helpers, cfg80211/mac80211-facing structures from `iwl-mei.h`, SAP wire definitions from `sap.h`, packet filtering from `net.c`, and tracepoints from `trace.h`/`trace-data.h`.

## Integration points
The module registers a `mei_cl_driver` for `MEI_WLAN_UUID`. It exports GPL symbols consumed by iwlwifi. It registers a netdev RX handler when AMT/CSME wireless is enabled, invokes `iwl_mei_ops` callbacks back into iwlwifi, and supplies debugfs knobs for status, startup retry, and ownership request.

## Risks
Shared queue pointer validation, wraparound copying, and queue room accounting are critical; errors can drop packets or corrupt DMA-visible memory. The global singleton and cached iwlwifi state require strict `iwl_mei_mutex`, RCU, rtnl, and `data_q_lock` ordering. Removal explicitly acknowledges possible IOMMU errors if CSME does not observe `HOST_GOES_DOWN`. Timeouts for ownership, PLDR, and NVM retrieval can affect resume or recovery behavior.

## Test/build signals
Build coverage requires MEI, netdevice, debugfs optional paths, and SAP tracing configurations. Runtime signals include MEI bind/probe success, `SAP_ME_MSG_START_OK`, AMT state notifications, successful queue signaling, debugfs status, exported iwlwifi callbacks, NVM wait completion, PLDR ACKs, and absence of queue pointer/corruption errors in logs.
