# Research: sources/linux/drivers/net/ethernet/intel/iavf/iavf_common.c

## Purpose
This file provides common iavf hardware helper routines used across the VF driver. It converts driver statuses to strings, dumps AdminQ descriptors for debug, checks AdminQ liveness, sends queue-shutdown and VF-to-PF messages, performs direct AdminQ RSS key/LUT commands, and parses PF-provided VF resources into hardware capability fields.

## Important APIs/Data Structures
- Public functions include `iavf_stat_str`, `iavf_debug_aq`, `iavf_check_asq_alive`, `iavf_aq_queue_shutdown`, `iavf_aq_set_rss_lut`, `iavf_aq_set_rss_key`, `iavf_aq_send_msg_to_pf`, and `iavf_vf_parse_hw_config`.
- Static helpers `iavf_aq_get_set_rss_lut` and `iavf_aq_get_set_rss_key` build shared get/set command descriptors, though this file exposes only set wrappers.
- Uses `struct iavf_hw`, `struct libie_aq_desc`, `struct iavf_aqc_queue_shutdown`, `struct iavf_aqc_get_set_rss_lut`, `struct iavf_aqc_get_set_rss_key`, `struct iavf_aqc_get_set_rss_key_data`, and `struct virtchnl_vf_resource`.
- AQ opcodes come from `iavf_adminq_cmd.h`; command submission is through `iavf_asq_send_command`.

## Control Flow
- `iavf_stat_str` maps known `enum iavf_status` values to fixed strings and formats unknown values into `hw->err_str`.
- `iavf_debug_aq` checks the debug mask, prints descriptor fields, and optionally hex-dumps indirect command buffers.
- `iavf_check_asq_alive` requires a nonzero ASQ count and an enabled ATQ length register bit.
- `iavf_aq_queue_shutdown` fills a direct queue-shutdown descriptor, optionally marks driver unloading, and sends it synchronously.
- RSS key/LUT helpers fill direct descriptors with get/set opcodes, mark them as indirect buffer commands, encode valid VSI id and table type flags, then send the payload through ASQ.
- `iavf_aq_send_msg_to_pf` constructs the virtualization send opcode, stores virtchnl opcode/retval in descriptor cookies, marks indirect payload flags if needed, defaults to async command details, and submits the message.
- `iavf_vf_parse_hw_config` consumes the first and subsequent VSI resources, fills device capability queue/vector/DCB fields, and copies the SR-IOV VSI default MAC into hardware permanent/current MAC addresses.

## Dependencies
- Includes Linux virtchnl and bitfield helpers plus iavf type, AdminQ, and prototype headers.
- Depends on AdminQ send support, register accessors, libie AQ descriptor helpers, endian conversions, debug infrastructure, and Ethernet address helpers.

## Integration Points
- Used during probe/reset setup, AdminQ shutdown, VF-to-PF virtchnl messaging, RSS configuration, and resource parsing after PF negotiation.
- `iavf_adminq.c` calls `iavf_aq_queue_shutdown` during AdminQ teardown.
- Higher-level virtchnl code uses `iavf_aq_send_msg_to_pf` to send requests and resource parsing to initialize adapter capabilities.

## Risks
- `iavf_aq_send_msg_to_pf` defaults to async behavior; callers expecting completion must supply explicit command details.
- RSS key/LUT command flags and payload sizes must match firmware ABI exactly.
- Debug dumps can expose command buffer contents in kernel logs when debug masks are enabled.
- Resource parsing assumes the PF's resource message is valid and iterates `num_vsis`; upstream message validation must bound the buffer.

## Test/Build Signals
- Build checks alignment with AdminQ command layouts and `struct iavf_hw` fields.
- Runtime signals include successful VF resource parsing, PF communication through AdminQ, RSS key/LUT programming, clean queue shutdown, and useful AQ debug output under enabled debug masks.
