# Research: sources/linux/include/uapi/linux/seg6_genl.h

## Purpose
`seg6_genl.h` defines the generic netlink family identity and command/attribute numbers for SRv6 global configuration, especially HMAC-related state.

## Important APIs/Data Structures
The family is named `SEG6` with version `0x1`. Attribute enums include HMAC key ID, secret, algorithm, and HMAC info. Command enums include unspecified, set HMAC, dump HMAC, and set tunnel source address, with max constants for validation.

## Control Flow
Userspace sends generic netlink commands to the `SEG6` family. The kernel validates the command and attributes, updates SRv6 global state such as HMAC keys or tunnel source address, and returns acknowledgements or dump responses.

## Dependencies
The header is self-contained at the preprocessor level but relies on generic netlink conventions and SRv6 kernel support.

## Integration Points
Integration points include `iproute2` SRv6 commands, kernel generic netlink handlers, SRv6 HMAC validation, and route/tunnel configuration workflows.

## Risks
HMAC secrets are sensitive and must be validated and stored carefully. Attribute numbering is ABI-stable, so new attributes must be appended without changing existing values. Userspace should probe family availability and version.

## Test/Build Signals
Signals include generic netlink family discovery, set/dump HMAC key tests, tunnel source configuration tests, invalid attribute rejection, and compatibility tests with `iproute2`.

