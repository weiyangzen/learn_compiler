# Research: sources/linux/drivers/usb/typec/ucsi/ucsi_huawei_gaokun.c

## Purpose
This file implements the UCSI and DisplayPort-altmode glue for the Huawei Matebook E Go embedded controller. It exposes EC-backed UCSI operations and tracks vendor USB events to update Type-C orientation, mux state, and HPD bridge state.

## Important APIs and Data Structures
`struct gaokun_ucsi` stores the EC pointer, UCSI handle, notifier, delayed registration work, version, and a dynamic port array. `struct gaokun_ucsi_port` keeps per-port completion, spinlock, CC orientation, mux mode, DP pin assignment, SVID, HPD state, HPD IRQ, and optional DRM AUX bridge. `struct gaokun_ucsi_reg` mirrors the EC register packet containing port count, update bitmap, port data, checksum, and reserved byte.

## Control Flow
Probe initializes port state from EC register data, creates optional DP HPD bridges from child nodes, creates a UCSI instance, and delays notifier/UCSI registration because the EC cannot handle early UCSI reliably. UCSI reads fetch an EC read buffer and split CCI from message-in data; controls write the command into the EC write buffer. EC UCSI events notify UCSI core and may wait briefly for a following USB event. EC USB events complete port acknowledgements, refresh port data, notify the DP bridge, and acknowledge PAN handling back to the EC.

## Dependencies
The driver depends on the Huawei Gaokun EC platform data API, UCSI core, Type-C and USB PD constants, DisplayPort altmode definitions, DRM AUX HPD bridge helpers, auxiliary bus, notifier blocks, completions, delayed work, and firmware child-node parsing.

## Integration Points
It binds to the Gaokun EC auxiliary UCSI device. It bridges EC events `EC_EVENT_UCSI` and `EC_EVENT_USB` into `ucsi_notify_common()`, `typec_set_orientation()`, `drm_aux_hpd_bridge_notify()`, and EC PAN acknowledgements.

## Risks
Port data is vendor-specific and compactly bit-packed, so mask or index mistakes can produce wrong orientation or DP mode. The fallback path that forces altmode when no USB event arrives is timing-sensitive. `GET_IDX()` assumes a single useful update bit. Registration is intentionally delayed, leaving early events dependent on EC behavior.

## Test and Build Signals
Build requires the Gaokun EC platform data header, UCSI, Type-C altmode, and DRM bridge support. Runtime signals include successful delayed UCSI registration, correct connector count from EC, orientation changes for each port, HPD bridge connect/disconnect notifications, and PAN acknowledgements after USB or fallback UCSI-triggered altmode handling.
