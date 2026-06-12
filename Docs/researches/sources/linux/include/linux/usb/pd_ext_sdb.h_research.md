# Research: sources/linux/include/linux/usb/pd_ext_sdb.h

## Purpose
Defines USB PD Extended Status Data Block (SDB) field indexes and event flag bits.

## Important APIs/Data Structures
`enum usb_pd_ext_sdb_fields` indexes the internal temperature, present input, present battery input, event flags, temperature status, and data size fields. Event bits include over-current protection (`USB_PD_EXT_SDB_EVENT_OCP`), over-temperature protection (`OTP`), over-voltage protection (`OVP`), and constant-current/constant-voltage mode (`CF_CV_MODE`).

## Control Flow
PD policy code parses a `PD_EXT_STATUS` payload by field index, then checks the event flag byte for protection or charging-mode events.

## Dependencies
Depends on the PD stack agreeing that the status payload is indexed by `enum usb_pd_ext_sdb_fields`. It uses `BIT()` from common kernel bit helpers through includers.

## Integration Points
Used by Type-C/PD policy managers, charger logic, and diagnostics that consume PD extended status messages.

## Risks
Indexes are positional ABI for the extended status payload. Reading the wrong byte as `EVENT_FLAGS` or ignoring protection bits can lead to incorrect thermal or power decisions.

## Test/Build Signals
Signals include parsing synthetic and real PD extended status messages, validating each field index, and policy behavior for OCP/OTP/OVP and CC/CV event flags.
