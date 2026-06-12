# Research: sources/linux/include/uapi/linux/ipmi_msgdefs.h

## Purpose
`ipmi_msgdefs.h` collects common IPMI protocol constants used by IPMI user-space and kernel interfaces. It names net functions, command numbers, completion codes, channel protocols, and channel media types.

## Important APIs/Data Structures
The file is macro-only. It defines sensor/event, application, storage, and firmware netfn values; common commands such as get device ID, reset, get/send message, global enables, SEL entry, and channel info; BMC global enable bits; `IPMI_MAX_MSG_LENGTH`; completion/error codes; channel protocol IDs; and channel medium IDs.

## Control Flow
IPMI request builders choose a netfn and command from these constants, pass them through structures such as `ipmi_msg`, and interpret completion codes returned in responses. Channel discovery code uses protocol and medium constants to classify the transport behind a channel.

## Dependencies
The header has no include dependencies beyond its guard. It is included by `ipmi.h` and may be used by standalone IPMI tooling.

## Integration Points
It integrates with the IPMI host interface, BMC drivers, channel discovery, SEL/event handling, and tools that need stable names for command and completion-code values.

## Risks
The constants mirror protocol values, so incorrect substitutions cause wire-incompatible messages. `IPMI_MAX_MSG_LENGTH` bounds callers but does not validate per-command payload sizes. Some command semantics depend on IPMI specification context not encoded in the header.

## Test/Build Signals
Build checks should include this header through `ipmi.h` and directly. Runtime tests should validate known commands such as get device ID and confirm expected completion-code handling for success, busy, timeout, and invalid-command responses.
