# Research: sources/linux/include/uapi/linux/firewire-constants.h

## Purpose
This header exports IEEE 1394/FireWire protocol constants used by kernel and userspace FireWire interfaces.

## Important APIs/Data Structures
It defines transaction codes `TCODE_*`, lock extended codes `EXTCODE_*` and combined `TCODE_LOCK_*`, response codes `RCODE_*`, speed codes `SCODE_*`, acknowledgement codes `ACK_*`, and retry classes `RETRY_*`. There are no structs.

## Control Flow
No code executes here. FireWire cdev clients and kernel code use these constants to form requests, decode events, select speeds, and interpret packet completion status.

## Dependencies
The header is standalone and is included by `firewire-cdev.h`.

## Integration Points
It integrates with FireWire async transactions, lock requests, PHY/controller response handling, cdev events, and diagnostic packet tools.

## Risks
Values are protocol encodings, not arbitrary Linux constants. Changing them would corrupt wire-format packet interpretation. The lock-code aliases combine extended code bits, so parsers must distinguish normal transaction codes from lock subtypes.

## Test/Build Signals
Signals include FireWire cdev builds, userspace tool compilation, and packet encode/decode tests using known IEEE 1394 values.
