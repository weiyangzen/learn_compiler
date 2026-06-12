# Research: sources/linux/drivers/usb/typec/ucsi/ucsi_yoga_c630.c

## Purpose
This file implements Lenovo Yoga C630 EC-backed UCSI support, including quirks for broken EC alternate-mode reporting and DisplayPort HPD bridge updates for the right-side Type-C port.

## Important APIs and Data Structures
`struct yoga_c630_ucsi` stores the EC pointer, UCSI handle, optional DRM AUX bridge, notifier block, and EC-reported UCSI version. `yoga_c630_ucsi_ops` supplies UCSI read/control callbacks plus quirk hooks for sync control, alternate-mode cleanup, and connector capability updates. USB mux register bitfields decode mux, CC orientation, DP pin state, HPD state, and high-speed flags.

## Control Flow
Probe scans child nodes and allocates a DP HPD bridge only for port 0, creates UCSI, reads the EC UCSI version, registers EC notifications, registers UCSI, and then adds the bridge. EC USB or HPD events read the mux register, set port orientation, notify the DP bridge, and signal connector change for connector 1. EC UCSI events read CCI and pass it to `ucsi_notify_common()`. Sync-control fakes DP altmode for connector 1, suppresses connector 2 altmodes, and fixes off-by-one current alternate-mode results.

## Dependencies
The file depends on Lenovo Yoga C630 EC platform data, UCSI core, Type-C DisplayPort constants, DRM AUX HPD bridge helpers, auxiliary bus, notifier blocks, firmware child-node parsing, and bitfield helpers.

## Integration Points
It binds as a Yoga C630 EC auxiliary UCSI device. It integrates with `yoga_c630_ec_ucsi_read()`, `yoga_c630_ec_ucsi_write()`, `yoga_c630_ec_read16()`, EC notifier events, UCSI connector-change notification, and Type-C/DRM HPD paths.

## Risks
The driver intentionally works around EC misreporting; changes in EC firmware could invalidate the faked DP altmode or duplicate-altmode filtering. Only connector 1 is marked orientation-aware even though UCSI exposes multiple connectors. Register decoding assumes the EC USB mux layout stays stable.

## Test and Build Signals
Build requires the Lenovo EC platform data header, UCSI, Type-C DP, auxiliary bus, and DRM bridge support. Runtime signals include successful UCSI registration, EC notifier delivery, `Get Alternate Modes` behavior matching the quirks, orientation changes from the USB mux register, and HPD notifications when DP state changes.
