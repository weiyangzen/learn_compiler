# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/mei/sap.h

## Purpose
This header defines the SAP protocol ABI used between the host iwlwifi/iwlmei side and the CSME wireless firmware. It documents the MEI signaling channel, shared-memory data channel, startup handshake, ownership transfer, host/driver state notifications, and packet/data message model.

## Important APIs/data structures
Important wire structures include `iwl_sap_me_msg_hdr`, `iwl_sap_me_msg_start`, `iwl_sap_me_msg_start_ok`, `iwl_sap_hdr`, `iwl_sap_msg_dw`, `iwl_sap_notif_connection_info`, `iwl_sap_notif_conn_status`, `iwl_sap_notif_host_link_up`, `iwl_sap_notif_host_link_down`, `iwl_sap_notif_host_nic_info`, `iwl_sap_notif_sar_limits`, `iwl_sap_nvm`, `iwl_sap_oob_filters`, `iwl_sap_csme_filters`, `iwl_sap_cb_data`, and PLDR request/ACK/end structures. Enums define ME message IDs, SAP notification/data IDs, NIC owners, auth/cipher mappings, rfkill bits, suspend flags, filter flags, and PLDR status.

## Control flow
The header does not execute logic, but it encodes the expected flows: ME `START`/`START_OK`, repeated `CHECK_SHARED_AREA` signaling, host state notifications, CSME state/filter/ownership replies, host ownership confirmation, CSME ownership requests, packet filter delivery, DHCP callback data, NVM request/response, and PLDR request/ACK/end sequencing.

## Dependencies
It includes `mei/iwl-mei.h` for shared user-visible MEI data types and maps SAP auth/cipher values to iwlmei AKM/cipher constants. It relies on Linux endian types and packed layout conventions.

## Integration points
`main.c` uses these message IDs and structures for SAP queue serialization, command dispatch, NVM conversion, PLDR, host association, rfkill, SAR, NIC info, and ownership. `net.c` uses the filter and callback-data layouts. Trace headers include SAP headers to decode command/data payloads.

## Risks
This file defines a firmware ABI, so field order, packing, endian conversion, and enum numeric values are high risk. Several comments still mark fields as TODO/TBD, making behavior dependent on firmware expectations. Any version change must coordinate with shared-memory sizing and startup negotiation in `main.c`.

## Test/build signals
Build signals include no packed-structure or endian type warnings. Runtime validation comes from successful SAP startup version negotiation, correct CSME parsing of host notifications, correct host parsing of CSME filters/NVM/ownership messages, and tracepoint decoding of SAP headers.
