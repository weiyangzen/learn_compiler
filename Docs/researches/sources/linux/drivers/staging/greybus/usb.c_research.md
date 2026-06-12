# Research: sources/linux/drivers/staging/greybus/usb.c

## Purpose
This file sketches a Greybus USB host-controller bridge. It creates a USB HCD backed by Greybus operations for host start/stop and hub control, but the driver is intentionally disabled during probe.

## Important APIs/Data Structures
`struct gb_usb_device` stores the Greybus connection and gbphy device inside the HCD private area. The file defines Greybus USB operation payloads for hub control and a `struct hc_driver` named `usb_gb_hc_driver` with HCD callbacks.

## Control Flow
Probe allocates a USB HCD, creates and enables a Greybus connection, stores driver data, and sets `hcd->has_tt`. It then always warns that the protocol is disabled and returns `-EPROTONOSUPPORT`, unwinding the connection and HCD. If enabled in the future, `hcd_start()` and `hcd_stop()` would map to Greybus start/stop operations, and `hub_control()` would proxy root-hub requests over Greybus.

## Dependencies
The file depends on Greybus, gbphy, Linux USB core, and USB HCD infrastructure.

## Integration Points
It registers as a gbphy driver for `GBPHY_PROTOCOL(GREYBUS_PROTOCOL_USB)`. Its intended upper integration is `usb_add_hcd()` and root hub handling; its lower integration is the Greybus USB protocol.

## Risks
URB enqueue/dequeue are stubs returning `-ENXIO`, and probe is hard-disabled because required USB core changes were not upstream. `remove()` assumes an HCD was added, which is not reached in the current disabled path but would matter if the disable block changes.

## Test/Build Signals
Build success verifies USB HCD and Greybus symbols. Runtime currently should show "USB protocol disabled" and fail probe with `-EPROTONOSUPPORT`. A future enabled build would need root hub control tests plus real URB scheduling, which is absent here.
