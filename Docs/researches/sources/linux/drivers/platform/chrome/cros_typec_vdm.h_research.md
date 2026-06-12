# Research: sources/linux/drivers/platform/chrome/cros_typec_vdm.h

## Purpose
This header declares the Chrome EC Type-C VDM bridge used by the Chrome EC Type-C implementation.

## Important APIs/Data Structures
It exports `port_amode_ops`, a `struct typec_altmode_ops` used for port altmodes that send VDMs through the EC. It also declares `cros_typec_handle_vdm_attention` and `cros_typec_handle_vdm_response`, both operating on `struct cros_typec_data` and a port number.

## Control Flow
There is no local runtime control flow. Callers install `port_amode_ops` on altmodes and invoke the response handlers when EC status/event processing detects VDM attention or response data.

## Dependencies
The header depends on Type-C altmode declarations and on the caller having visibility of `struct cros_typec_data`, which is declared in the Chrome EC Type-C implementation header.

## Integration Points
This is the interface between `cros_ec_typec` event processing and the VDM support implementation in `cros_typec_vdm.c`.

## Risks
Because it only forward-declares by usage, include ordering must provide `struct cros_typec_data` where needed. The operations object is shared global state; changes to its callbacks affect all port altmodes using this header.

## Test/Build Signals
Build should confirm the header resolves with `cros_ec_typec` users and links against `cros_typec_vdm.c`. Runtime validation belongs to the C file's VDM response and outbound request paths.
