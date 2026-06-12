# Research: sources/linux/drivers/net/ethernet/intel/ice/virt/rss.c

## Purpose

This file implements the ICE PF-side virtchnl RSS handlers for VFs. It translates VF-provided virtchnl RSS protocol/header descriptions into ICE flow profile hash configuration, programs RSS key/LUT/hash-function state on the VF VSI, and handles both structured and raw RSS profile requests.

## Important APIs/Data Structures

- Public handlers exported through `rss.h`: `ice_vc_handle_rss_cfg()`, `ice_vc_config_rss_key()`, `ice_vc_config_rss_lut()`, `ice_vc_config_rss_hfunc()`, `ice_vc_get_rss_hashcfg()`, and `ice_vc_set_rss_hashcfg()`.
- `ice_vc_hdr_list` maps `VIRTCHNL_PROTO_HDR_*` values to `ICE_FLOW_SEG_HDR_*` bits.
- `ice_vc_hash_field_list` maps virtchnl field selectors to `ICE_FLOW_FIELD_IDX_*` hash bits and aggregate hash masks.
- `struct ice_rss_hash_cfg` is the internal normalized RSS rule: `addl_hdrs`, `hash_flds`, `hdr_type`, and `symm`.
- `vf->hash_ctx` stores IP and GTPU RSS contexts so the driver can remove, reorder, and restore overlapping profiles.
- `struct ice_rss_raw_cfg` and `struct ice_parser_profile` are used for raw-packet RSS profiles.

## Control Flow

`ice_vc_handle_rss_cfg()` validates PF RSS support, negotiated advanced RSS capability, VF active state, RSS algorithm bounds, and VF VSI availability. For the special R asymmetric algorithm it only updates the VSI hash type. Otherwise it updates the VSI hash mode, then either parses a raw pattern when `proto_hdrs.count == 0` and `tunnel_level == 0`, or validates/parses structured protocol headers.

Structured rules flow through `ice_vc_validate_pattern()`, `ice_vc_parse_rss_cfg()`, and then `ice_add_rss_cfg_wrap()` or `ice_rem_rss_cfg_wrap()`. The add wrapper runs pre-processing to remove or move conflicting IP/GTPU contexts, calls `ice_add_rss_cfg()`, and records/moves back affected contexts. Removal calls `ice_rem_rss_cfg()` and clears the matching saved context.

Key, LUT, and hash-function handlers perform active/VSI/RSS checks and call `ice_set_rss_key()`, `ice_set_rss_lut()`, or `ice_set_rss_hfunc()`. Hash config capability get/set uses `ICE_DEFAULT_RSS_HASHCFG`, `ice_rem_vsi_rss_cfg()`, and `ice_add_avf_rss_cfg()`.

## Dependencies

The implementation depends on virtchnl structures and opcodes from Linux AVF virtchnl headers, ICE VF state from `ice_vf_lib_private.h`, core ICE VSI/PF structures from `ice.h`, and flow/parser routines such as `ice_add_rss_cfg()`, `ice_rem_rss_cfg()`, `ice_update_vsi()`, `ice_flow_set_parser_prof()`, and `ice_parser_*()`.

## Integration Points

`virtchnl.c` installs these handlers in the default and representor `ice_virtchnl_ops` tables and dispatches RSS opcodes to them. The handlers respond to VFs through `ice_vc_send_msg_to_vf()`, update the VF VSI hardware context, and maintain per-VF RSS profile caches that are shared across subsequent add/delete operations.

## Risks

RSS rule ordering is sensitive for overlapping GTPU and IP profiles; incorrect moveout/moveback behavior can shadow more specific flows or leave stale contexts. Raw RSS parsing allocates buffers and builds parser profiles from VF-supplied packet/mask data, so length validation and cleanup paths are important. Several errors collapse to `VIRTCHNL_STATUS_ERR_PARAM`, which protects the PF but can make VF-side diagnosis hard. The code assumes `ice_get_vf_vsi()` succeeds before some wrapper paths; callers must preserve the validation order.

## Test/Build Signals

Build requires ICE SR-IOV/virtchnl support and the ICE parser/flow infrastructure. Useful signals are VF virtchnl RSS add/delete success, RSS key/LUT programming, nonzero and zero `SET_RSS_HASHCFG` behavior, raw RSS profile add/remove, and GTPU rule ordering tests where extended-header, uplink, and downlink rules are added in different sequences.
