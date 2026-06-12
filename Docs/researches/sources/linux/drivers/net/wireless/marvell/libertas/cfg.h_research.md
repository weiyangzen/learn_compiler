# Research: sources/linux/drivers/net/wireless/marvell/libertas/cfg.h

## Purpose
This header declares the Libertas cfg80211-facing API used by the rest of the driver. It keeps wiphy allocation/registration, scan cleanup, disconnect, and cfg80211 event notification entry points visible without exposing implementation details from `cfg.c`.

## Important APIs/Data Structures
The header declares `lbs_cfg_alloc`, `lbs_cfg_register`, `lbs_cfg_free`, `lbs_send_disconnect_notification`, `lbs_send_mic_failureevent`, `lbs_scan_done`, `lbs_scan_deinit`, and `lbs_disconnect`. It forward-declares `struct device`, `struct lbs_private`, `struct regulatory_request`, and `struct wiphy`.

## Control Flow
There is no executable control flow. Driver setup calls allocation before full private state is initialized, registration after firmware setup, scan cleanup during teardown, and free during final release. Firmware event handlers call notification helpers when disconnect or MIC failure events arrive.

## Dependencies
The header depends on cfg80211 types such as `struct wireless_dev` and on Libertas private state being defined by including users. It intentionally uses forward declarations to keep compile dependencies small.

## Integration Points
`cmdresp.c` uses the event notification declarations. Main card lifecycle code uses the allocation, registration, deinit, and free declarations. Command and association paths use `lbs_disconnect` to request firmware deauthentication.

## Risks
Call ordering matters: `lbs_cfg_register` assumes firmware-derived fields in `struct lbs_private` are valid, while `lbs_cfg_free` must not run before users of the wiphy/netdev are stopped. The header does not encode those lifecycle constraints.

## Test/Build Signals
Build signal is successful inclusion from cfg80211, command-response, and main lifecycle code. Runtime signal is clean wiphy registration/unregistration, scan cancellation during device removal, and correct cfg80211 disconnect/MIC notifications from firmware events.
