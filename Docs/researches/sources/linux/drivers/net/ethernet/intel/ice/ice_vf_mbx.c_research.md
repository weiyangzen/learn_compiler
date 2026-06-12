# Research: sources/linux/drivers/net/ethernet/intel/ice/ice_vf_mbx.c

## Purpose
`ice_vf_mbx.c` implements low-level PF-to-VF mailbox sending, hardware-to-virtchnl link-speed conversion, and malicious-VF mailbox overflow detection. It also contains E830-specific VF mailbox in-flight counter helpers.

## Important APIs/Data Structures
`ice_aq_send_msg_to_vf` sends a mailbox Admin Queue command using `ice_mbx_opc_send_msg_to_vf`. `ice_conv_link_speed_to_virtchnl` converts hardware link-speed bits either to Mbps or legacy virtchnl enum values. Mailbox abuse detection centers on `struct ice_mbx_snapshot`, `struct ice_mbx_snap_buffer_data`, `struct ice_mbx_vf_info`, and `struct ice_mbx_data`. The external state-machine entry point is `ice_mbx_vf_state_handler`. Maintenance helpers are `ice_mbx_clear_malvf`, `ice_mbx_init_vf_info`, and `ice_mbx_init_snapshot`. E830 helpers are `ice_mbx_vf_dec_trig_e830` and `ice_mbx_vf_clear_cnt_e830`.

## Control Flow
PF responses fill an AQ descriptor, encode virtchnl opcode and status in descriptor cookies, optionally mark the buffer as read data, and submit it on `hw->mailboxq`. The malicious mailbox detector starts each interrupt window in `ICE_MAL_VF_DETECT_STATE_NEW_SNAPSHOT`, captures mailbox head/tail and message counts, then either traverses the static snapshot or enters detection when pending messages exceed a watermark. In detect state, each message increments the VF's `msg_count`; reaching `ICE_ASYNC_VF_MSG_THRESHOLD` marks the VF malicious and reports it only once until reset/clear.

## Dependencies
The file includes `ice_common.h` and `ice_vf_mbx.h`. It uses Admin Queue descriptors and send helpers, mailbox queue ring state, register IO macros, virtchnl link-speed constants, and E830 mailbox registers.

## Integration Points
Virtchnl response code calls `ice_aq_send_msg_to_vf` indirectly through higher-level send helpers. VF initialization and reset call mailbox info initialization or clearing. Interrupt processing is expected to call `ice_mbx_vf_state_handler` for each mailbox message after filling `ice_mbx_data`. E830 paths use hardware counters instead of the software malicious-VF list when the mailbox-limit feature is supported.

## Risks
The detection algorithm depends on sane `max_num_msgs_mbx` and `async_watermark_val` inputs; invalid values cause `-EINVAL` and disable detection for that call. Snapshot traversal uses circular queue arithmetic, so head/tail accounting errors can miss or misattribute bursts. The 63-message threshold is policy, not a protocol guarantee. Link speed conversion uses `fls(link_speed) - 1`, so callers must pass valid nonzero hardware speed bitmasks.

## Test/Build Signals
Build requires `CONFIG_PCI_IOV` for full implementations. Runtime signals include successful virtchnl responses, correct link speed reported to older and newer VFs, malicious VF reports after excessive asynchronous mailbox traffic, counter clearing after VF reset, and no repeated malicious reports until the VF tracking state is reset.
