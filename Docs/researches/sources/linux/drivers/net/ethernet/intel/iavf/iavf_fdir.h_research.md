# Research: sources/linux/drivers/net/ethernet/intel/iavf/iavf_fdir.h

## Purpose

`iavf_fdir.h` defines the local Flow Director filter model used by iavf and declares the FDIR helper API implemented in `iavf_fdir.c`. It is the shared contract between ethtool ntuple handling, tc u32 raw filtering, and the AQ/virtchnl filter send paths.

## Important APIs/Data Structures

- `enum iavf_fdir_fltr_state_t` models the lifecycle of a filter:
  - add/delete/disable request states are local work to be sent to the PF.
  - pending states indicate an outstanding PF request.
  - inactive means the filter is retained locally but not installed, usually while link is down.
  - active means the PF has accepted the filter.
- `enum iavf_fdir_flow_type` enumerates supported structured filter types: IPv4/IPv6 TCP, UDP, SCTP, AH, ESP, "other", plus non-IP L2.
- `IAVF_FLEX_WORD_NUM` limits ethtool user-defined flex words to two because ethtool exposes two `m_ext.data[]` words.
- `struct iavf_flex_word` stores an offset and 16-bit word for protocol-specific flex matching.
- `struct iavf_ipv4_addrs`, `struct iavf_ipv6_addrs`, `struct iavf_fdir_eth`, `struct iavf_fdir_ip`, and `struct iavf_fdir_extra` store match data and masks.
- `struct iavf_fdir_fltr` is the central bookkeeping object. It stores list linkage, flow type, match data/masks, action, flex metadata, IDs/locations, queue index, raw tc u32 handle, and the prebuilt `struct virtchnl_fdir_add` message.
- `iavf_is_raw_fdir()` classifies filters as raw when no parsed protocol headers are present in the virtchnl add message.
- Declarations expose validation, virtchnl message fill, printing, duplicate check, add/delete, and find helpers.

## Control Flow

This header does not implement control flow beyond `iavf_is_raw_fdir()`. Its state enum documents the intended add/delete/disable transitions used by `iavf_fdir.c` and `iavf_main.c`.

A typical structured ethtool filter is allocated, populated, validated, converted into `vc_add_msg`, placed on `adapter->fdir_list_head`, marked `ADD_REQUEST`, and later moved to pending/active by virtchnl completion code outside this header.

A raw tc u32 filter is identified by `cls_u32_handle` and usually has raw virtchnl header bytes instead of parsed protocol headers; `iavf_is_raw_fdir()` lets shared list helpers distinguish these from ethtool-location filters.

## Dependencies

- Forward-declared `struct iavf_adapter` avoids pulling the full adapter definition into every includer.
- Uses Linux kernel types such as `__be16`, `__be32`, `u8`, `u16`, `u32`, `struct in6_addr`, and `struct list_head`.
- Uses virtchnl types including `enum virtchnl_action` and `struct virtchnl_fdir_add`.
- Consumers depend on `iavf.h` or equivalent includes to provide the missing kernel and virtchnl type definitions.

## Integration Points

- Included by `iavf.h` or directly/indirectly by the iavf source files that manage filters.
- `iavf_ethtool.c` uses the flow enum and filter structure to translate ethtool RX flow specs.
- `iavf_fdir.c` owns most function implementations and interprets the data/mask fields.
- `iavf_main.c` manipulates `struct iavf_fdir_fltr` state during open, close, reset, tc u32 offload, feature disable, and removal.
- Virtchnl completion handling outside this file must update the same `state` values consistently.

## Risks

- The state enum is shared implicitly across files; adding or reordering states without auditing all switch/if chains can break lifecycle handling.
- `iavf_is_raw_fdir()` depends on `vc_add_msg.rule_cfg.proto_hdrs.count` being initialized. Uninitialized filter objects could be misclassified.
- The flex-word limit is tied to ethtool ABI assumptions; increasing it requires checking both ethtool parsing and virtchnl packet-header capacity.
- The filter object embeds the full virtchnl add message. Callers must keep data/masks and `vc_add_msg` synchronized after mutation.

## Test/Build Signals

- Build coverage should ensure all includers see definitions for `struct list_head`, `struct in6_addr`, and virtchnl FDIR types.
- Functional validation happens through ethtool and tc u32 add/delete flows.
- State-machine tests should exercise add pending, delete pending, disable pending, inactive restoration, and feature-disable cleanup paths.
- Raw-vs-structured detection should be covered by adding both ethtool ntuple filters and tc u32 raw filters.
