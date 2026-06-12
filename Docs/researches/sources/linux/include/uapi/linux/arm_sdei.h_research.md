# Research: sources/linux/include/uapi/linux/arm_sdei.h

## Purpose
`arm_sdei.h` defines ARM Software Delegated Exception Interface function IDs, version decoding helpers, status codes, event registration flags, event states, and event information selectors.

## Important APIs/Data Structures
The header defines `SDEI_1_0_FN_BASE`, `SDEI_1_0_FN(n)`, specific SDEI function IDs for version, event register/enable/disable/context/complete/unregister/status/info/routing, PE mask/unmask, interrupt bind/release, and resets. It also provides version field masks, error constants such as `SDEI_NOT_SUPPORTED`, routing modes, event status bits, completion codes, and event type/priority values.

## Control Flow
ARM software invokes SDEI calls using the defined function IDs, decodes version values with `SDEI_VERSION_*`, registers and enables events, handles delegated exceptions, and completes them with handled or failed status.

## Dependencies
The header has no includes and is a pure constant/macro ABI.

## Integration Points
It integrates Linux, firmware, hypervisors, and low-level ARM tooling around SDEI call numbers and result codes.

## Risks
Function IDs and bit layouts must match the firmware specification. Mis-decoding version or event status can produce incorrect feature detection or event routing.

## Test/Build Signals
Signals include ARM build coverage, macro-value tests against the SDEI specification, firmware-call smoke tests, and event registration/completion tests on SDEI-capable systems.
