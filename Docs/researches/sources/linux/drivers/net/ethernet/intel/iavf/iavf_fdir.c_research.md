# Research: sources/linux/drivers/net/ethernet/intel/iavf/iavf_fdir.c

## Purpose

`iavf_fdir.c` implements Flow Director filter validation, virtchnl message construction, logging, duplicate detection, and local list management for iavf. It is the core support layer used by both ethtool ntuple filters and tc u32 raw filters.

The file converts an internal `struct iavf_fdir_fltr` into `struct virtchnl_fdir_add` protocol headers and action sets that can be sent to the PF. It also controls local filter state transitions for add/delete scheduling.

## Important APIs/Data Structures

- `iavf_validate_fdir_fltr_masks()` rejects partial masks and allows only all-zero or all-one masks for supported fields.
- Protocol fill helpers create `struct virtchnl_proto_hdrs` entries for Ethernet, IPv4, IPv6, TCP, UDP, SCTP, AH, ESP, L2TPv3, GTP-U, PFCP, and NAT-T-ESP.
- `iavf_fill_fdir_add_msg()` is the exported builder that fills `fltr->vc_add_msg`.
- `iavf_print_fdir_fltr()` emits readable filter details for supported flow types.
- `iavf_fdir_is_dup_fltr()` checks whether an equivalent non-raw filter already exists.
- `iavf_find_fdir_fltr()` locates a filter by ethtool location or raw tc u32 handle.
- `iavf_fdir_add_fltr()` inserts a filter in the adapter list, updates active count, sets initial state, and schedules an add AQ request if link is up.
- `iavf_fdir_del_fltr()` marks active filters for PF deletion or frees inactive filters immediately.

## Control Flow

Mask validation runs before message construction for ethtool-derived filters. It checks Ethernet type, IPv4 or IPv6 addresses, TOS/traffic class, protocol, ports, SPI, and the first four bytes of L4 header. Any partial mask goes to the common error path and returns `-EOPNOTSUPP`.

Message construction always starts with an Ethernet header. The flow type then determines whether IPv4 or IPv6 is added and which L4/protocol helper runs. TCP/UDP/SCTP helpers add source and destination ports when fully masked. AH/ESP helpers add SPI when fully masked. IPv4/IPv6 "other" supports L2TPv3 session ID when protocol 115 and `l4_header` is fully masked.

UDP supports extra flex parsing for specific destination ports. GTP-U uses flex words to set TEID and optionally PSC QFI through a GTP-U extension header. NAT-T-ESP builds a nonzero SPI from two flex words. PFCP accepts the S field/message-type word. Unsupported ports or offsets fail.

After headers are filled, `iavf_fill_fdir_add_msg()` sets the VSI id, a one-entry action set, the virtchnl action type, and queue index.

Local filter management is list based. Non-raw ethtool filters are inserted ordered by `loc`; raw tc u32 filters are not ordered by `loc` and are found by `cls_u32_handle`. Add state becomes `ADD_REQUEST` when link is up or `INACTIVE` when link is down. Deletion of active filters transitions to `DEL_REQUEST`; inactive filters are removed and freed immediately.

## Dependencies

- Internal types and helpers from `iavf.h` and `iavf_fdir.h`.
- Virtchnl FDIR protocol header macros such as `VIRTCHNL_SET_PROTO_HDR_TYPE()` and `VIRTCHNL_ADD_PROTO_HDR_FIELD_BIT()`.
- Linux network header structures including `ethhdr`, `iphdr`, `ipv6hdr`, `tcphdr`, `udphdr`, `sctphdr`, `ip_auth_hdr`, and `ip_esp_hdr`.
- Adapter state and helpers from other iavf files, including `adapter->fdir_list_head`, `adapter->fdir_fltr_lock`, `adapter->link_up`, `iavf_fdir_max_reached()`, `iavf_inc_fdir_active_fltr()`, `iavf_dec_fdir_active_fltr()`, and `iavf_schedule_aq_request()`.

## Integration Points

- `iavf_ethtool.c` constructs `struct iavf_fdir_fltr` objects from ethtool RX flow specs, calls validation/message fill, and then calls this file's add/delete/list helpers.
- `iavf_main.c` creates raw FDIR filters for tc u32 and uses `iavf_fdir_add_fltr()`/`iavf_fdir_del_fltr()` for lifecycle management.
- AQ scheduling uses `IAVF_FLAG_AQ_ADD_FDIR_FILTER` and `IAVF_FLAG_AQ_DEL_FDIR_FILTER`, which are consumed by `iavf_process_aq_command()` in `iavf_main.c`.
- Link down/up handling in `iavf_main.c` transitions FDIR filters between active, inactive, disable, and add-request states.

## Risks

- `iavf_fill_fdir_add_msg()` combines helper return values with bitwise OR in several cases. This preserves error indication but does not short-circuit; callers should not assume only the first failing helper ran.
- Flex-word protocol support is narrow and offset based. GTP-U extension-header ordering requires the extension marker before QFI, otherwise `-EINVAL` is returned.
- NAT-T-ESP explicitly rejects SPI zero, so IKE header format over port 4500 is unsupported.
- Duplicate detection skips raw filters and compares data structures, not all state fields; raw tc u32 duplicates are keyed by handle through list lookup.
- Filter state changes rely on PF completion paths outside this file. A filter may remain pending or busy if the PF does not respond.
- List helpers require correct locking. `iavf_find_fdir_fltr()` documents that the caller must already hold the lock.

## Test/Build Signals

- Build should catch virtchnl protocol-header macro or struct layout drift.
- Ettool ntuple tests should validate all supported flow mappings and full/empty mask rules.
- UDP flex tests should cover GTP-U TEID, GTP-U PSC QFI, PFCP S field, NAT-T-ESP SPI, invalid offsets, and unsupported UDP destination ports.
- Tc u32 tests should cover raw filter add/delete by handle and coexistence with ethtool filters.
- Runtime confirmation depends on PF virtchnl responses and filter state transitions handled outside this file.
