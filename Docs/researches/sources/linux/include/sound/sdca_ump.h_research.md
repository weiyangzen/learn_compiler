# Research: sources/linux/include/sound/sdca_ump.h

## Purpose
This header declares SDCA UMP-style message ownership and transfer helpers used for SDCA entities that exchange variable messages through offset and length controls.

## Important APIs and Data Structures
Ownership APIs are `sdca_ump_get_owner_host()` and `sdca_ump_set_owner_device()`. Message APIs are `sdca_ump_read_message()` and `sdca_ump_write_message()`, which use device and function regmaps plus SDCA function, entity, and control descriptors. Timeout helpers `sdca_ump_cancel_timeout()` and `sdca_ump_schedule_timeout()` operate on `struct delayed_work`.

## Control Flow
Message exchange begins by taking or checking ownership, then reading or writing message data using selector controls for offset and length. Read operations allocate or return a message buffer through `void **msg`; write operations provide an explicit message offset, buffer pointer, and length. Timeout helpers manage delayed ownership or transfer timeouts.

## Dependencies
The header depends on regmap, Linux device objects, SDCA parsed function/entity/control data, ASoC component context, and delayed work. It shares SDCA UMP mode and owner enums from the SDCA function model.

## Integration Points
It supports SDCA HID, extension, firmware/file-download, authentication, or opaque message flows that use SDCA message offset/length controls. It also integrates with interrupt-driven flows that need to schedule or cancel message-transfer timeouts.

## Risks
Ownership transitions are timing-sensitive; reading while the device owns the buffer or writing while the host owns stale state can corrupt message exchange. Offset and length selectors must match the entity’s descriptor. Buffer allocation and message length validation are critical because the API exposes raw `void *` message data.

## Test and Build Signals
Build signals include SDCA message users compiling with regmap and delayed-work support. Runtime signals include successful owner handoff, correct message lengths, timeout cancellation after completion, no transfer beyond advertised buffers, and expected behavior for direct and indirect UMP modes.
