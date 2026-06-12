# Research: sources/linux/include/uapi/linux/ipmi_ssif_bmc.h

## Purpose
`ipmi_ssif_bmc.h` defines the UAPI payload shape for IPMI SSIF BMC messages. It is a small transport-specific header for SMBus System Interface payload exchange.

## Important APIs/Data Structures
The header defines `IPMI_SSIF_PAYLOAD_MAX` as 254 and `struct ipmi_ssif_msg`, which contains a payload length and fixed payload byte array.

## Control Flow
User space or a BMC-facing component fills `len` and `payload`, then passes the object through the SSIF BMC device path outside this header. Receivers use `len` to determine how many bytes in the fixed buffer are valid.

## Dependencies
The header includes `<linux/types.h>` for `__u8`.

## Integration Points
It integrates with SSIF BMC drivers and tooling that exchanges IPMI payloads over SMBus rather than the generic host-side IPMI ioctl interface.

## Risks
The fixed payload size requires strict length validation. The structure does not encode netfn, command, or addressing semantics separately; those are part of the payload protocol.

## Test/Build Signals
Build checks should verify structure size and inclusion. Runtime signals include accepting valid lengths up to `IPMI_SSIF_PAYLOAD_MAX`, rejecting or truncating oversize messages according to the driver contract, and preserving payload bytes exactly.
