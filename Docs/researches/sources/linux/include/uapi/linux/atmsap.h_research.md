# Research: sources/linux/include/uapi/linux/atmsap.h

## Purpose
`atmsap.h` defines ATM Service Access Point protocol identifiers and structures for BLLI/BHLI information.

## Important APIs/Data Structures
Constants enumerate layer 2 protocols, layer 3 protocols, high-layer identifiers, ITU-T modes, H.310 terminal/multiplexing values, and maximum BLLI/HLI counts. `struct atm_blli` describes low-layer protocol information with protocol-specific unions. `struct atm_bhli` describes high-layer information. `struct atm_sap` combines one BHLI and up to three BLLI entries. `blli_in_use()` tests whether a BLLI has protocol data.

## Control Flow
Userspace fills SAP information before SVC setup. Signaling code includes these fields in call setup or matching so peers can negotiate the expected protocol stack.

## Dependencies
The header includes `linux/atmapi.h` for alignment.

## Integration Points
It integrates ATM SVC signaling, `atm.h` socket options, atmsigd messages, and application-level service matching.

## Risks
Protocol identifiers must match ATM/ITU encodings. Partially filled unions can be ambiguous if protocol selector fields are not set consistently.

## Test/Build Signals
Signals include layout/alignment checks, SVC setup tests with BLLI/BHLI combinations, and parser tests for unused versus populated BLLI entries.
