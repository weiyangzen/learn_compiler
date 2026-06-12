# Research: sources/linux/drivers/platform/chrome/cros_typec_vdm.c

## Purpose
This file bridges USB Power Delivery Vendor Defined Messages between the Chrome EC and Linux Type-C altmode instances. It fetches pending VDM responses or attention messages from the EC and forwards them to matching altmode drivers, and it provides port altmode operations that send VDM requests back through the EC.

## Important APIs/Data Structures
The exported entry points are `cros_typec_handle_vdm_attention`, `cros_typec_handle_vdm_response`, and `port_amode_ops`. `port_amode_ops` supplies `.enter` and `.vdm` callbacks for Type-C port altmodes. The implementation uses EC command payloads `ec_params_typec_vdm_response`, `ec_response_typec_vdm_response`, `ec_params_typec_control`, and `struct typec_vdm_req`.

## Control Flow
Attention handling repeatedly calls `EC_CMD_TYPEC_VDM_RESPONSE` while the EC reports more attention messages. It extracts the VDM header, resolves the SVID/opos to a registered altmode with `typec_match_altmode`, and calls `typec_altmode_attention`.

Response handling fetches one EC VDM response, finds the matching altmode, and forwards header plus data objects to `typec_altmode_vdm`. For outbound requests, `cros_typec_port_amode_enter` builds an Enter Mode SVDM header and sends `TYPEC_CONTROL_COMMAND_SEND_VDM_REQ`. Generic VDM sending copies the header and VDO payload into `typec_vdm_req` and sends the same EC command.

## Dependencies
The file depends on the Chrome EC Type-C data structures from `cros_ec_typec.h`, EC command definitions, USB PD VDO macros, and Type-C altmode matching/forwarding APIs.

## Integration Points
`cros_ec_typec` calls the response handlers when EC Type-C status events indicate VDM activity. Port altmodes install `port_amode_ops` so Type-C framework requests are routed through the EC policy engine.

## Risks
Unregistered altmodes cause the message to be logged and dropped. The outbound VDM copy loop assumes `cnt` fits in the EC `typec_vdm_req` array. Enter Mode currently hardcodes SVDM version 2.0. Attention handling returns after the first error or unmatched altmode, possibly leaving remaining EC attention messages queued.

## Test/Build Signals
Build with Chrome EC Type-C and USB Type-C altmode support. Test VDM responses for registered and unregistered SVID/opos pairs, multi-attention draining, EC fetch failures, outbound Enter Mode and generic VDM command formatting, and altmode driver error propagation.
