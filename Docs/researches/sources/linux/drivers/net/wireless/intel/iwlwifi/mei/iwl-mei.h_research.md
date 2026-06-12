# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/mei/iwl-mei.h

## Purpose
`mei/iwl-mei.h` defines the public interface between iwlwifi and the iwlmei module, which communicates with CSME firmware through the Software Arbitration Protocol. It covers ownership transfer, CSME-provided NVM, RF-kill state, connection continuity, netdev datapath integration, country/power updates, and PLDR/alive notifications.

## Important APIs/Data Structures
- `struct iwl_mei_nvm` carries MAC/NVM/radio/channel data from CSME to iwlwifi.
- `enum iwl_mei_nvm_caps`, `enum iwl_mei_pairwise_cipher`, `enum iwl_mei_akm_auth`, and `enum iwl_mei_sap_version` mirror SAP-visible capability/auth/version values.
- `struct iwl_mei_conn_info` and `struct iwl_mei_colloc_info` describe CSME/host association context.
- `struct iwl_mei_ops` defines callbacks from iwlmei into iwlwifi: connection status, RF-kill, roaming restriction, SAP connected, and NIC stolen.
- Public APIs include connection status, NVM retrieval, ownership request, RF-kill/NIC/country/power updates, register/unregister, netdev binding, TX copy, association/disassociation/device state, PLDR request, and alive notification.
- When `CONFIG_IWLMEI` is disabled, inline stubs return neutral values or `-EOPNOTSUPP`.

## Control Flow
iwlwifi registers callbacks with `iwl_mei_register()`, may obtain CSME-supplied NVM before owning the NIC, requests ownership through SAP, and reports RF-kill, MAC, country, power, netdev, association, and device state changes back to iwlmei. During teardown it calls `iwl_mei_start_unregister()` and `iwl_mei_unregister_complete()`. Datapath calls can copy selected TX packets to CSME and allow iwlmei to inject packets through the registered netdev.

## Dependencies
It depends on Linux Ethernet/SKB/IEEE80211 types and, when enabled, on the separately built iwlmei module. The NVM parser includes this header to parse `struct iwl_mei_nvm`.

## Integration Points
This file is the bridge for CSME coexistence and ownership arbitration. It supports driver load while CSME owns the device by providing NVM through MEI, coordinates user-visible RF-kill when CSME has an active session, and integrates selected packet forwarding with the host netdev.

## Risks
The API has strict context rules: iwlwifi must not call iwlmei from non-sleepable flows or from callbacks originating in iwlmei. Only one device context is assumed. Ownership timing is sensitive; failure to connect within the CSME handoff window can cause CSME to reclaim the NIC. Datapath hooks can affect packet privacy/visibility and must be disabled before unregister completes.

## Test/Build Signals
Build signals include both enabled-module symbols and disabled stubs. Runtime signals include successful SAP connection, `iwl_mei_get_nvm()` returning usable NVM when CSME owns the NIC, ownership acquisition, correct RF-kill transitions, netdev RX/TX forwarding behavior, and clean unregister without callbacks after teardown.
