# Research: sources/linux/drivers/media/pci/bt8xx/dst_ca.h

## Purpose
Declares constants and minimal private state for the DST conditional-access driver.

## Important APIs/Data Structures
Defines `RETRIES` for CI command retry loops and CA tag constants such as `CA_APP_INFO_ENQUIRY`, `CA_APP_INFO`, `CA_INFO_ENQUIRY`, `CA_INFO`, `CA_PMT`, `CA_PMT_REPLY`, and MMI-related tags. `struct dst_ca_private` holds a `struct dst_state *` and a `struct dvb_device *`.

## Control Flow
No executable control flow. The header supplies numeric EN50221/DVB CA tag values used by `dst_ca.c` when parsing and building CA messages.

## Dependencies
Relies on forward visibility of `struct dst_state` and `struct dvb_device` from includers. It is included by `dst_common.h` and `dst_ca.c`.

## Integration Points
`dst_ca.c` consumes the tag constants for ioctl send/get message dispatch and hardware packet construction. `dst_common.h` declares `dst_ca_attach()` while including this header, tying CA support to the shared DST state contract.

## Risks
The tag constants are protocol values; changing them breaks userspace CAM communication. `struct dst_ca_private` is declared but not used in the inspected CA implementation, so it may be legacy or reserved for future integration.

## Test/Build Signals
Build validation is successful compilation of `dst_ca.c` and `dst_common.h` includers. Runtime validation is indirect through CA ioctls recognizing expected tags and retry behavior honoring `RETRIES`.
