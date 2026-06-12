# Research: sources/linux/net/core/ieee8021q_helpers.c

## Purpose
`ieee8021q_helpers.c` maps between traffic classification concepts used by IEEE 802.1Q and IETF DSCP. It provides queue-count-dependent Traffic Type to Traffic Class mapping and DSCP to IEEE 802.1Q Traffic Type mapping.

## Important APIs/Data Structures
Exported APIs are `ieee8021q_tt_to_tc()` and `ietf_dscp_to_ieee8021q_tt()`. The main data structures are static `u8` mapping tables for one through eight queues: `ieee8021q_1queue_tt_tc_map` through `ieee8021q_8queue_tt_tc_map`. Each table is indexed by `enum ieee8021q_traffic_type` values such as BK, BE, EE, CA, VI, VO, IC, and NC.

The `TT_MAP_SIZE_OK()` macro uses `compiletime_assert()` to ensure each table covers exactly `IEEE8021Q_TT_MAX` entries when selected in the switch.

## Control Flow
`ieee8021q_tt_to_tc()` validates the traffic type, switches on `num_queues`, verifies the selected table size at compile time, and returns the mapped traffic class. Queue counts outside one through eight return `-EINVAL` and log an error.

`ietf_dscp_to_ieee8021q_tt()` switches over DSCP constants. It maps default and AF1x traffic to best effort, CS1 to background, AF2x/CS2 to excellent effort, AF3x/CS3 to critical applications, AF4x/CS4 to video, CS5/EF/voice-admit to voice, CS6 to internetwork control, and CS7 to network control. Unlisted DSCP values fall back to `SIMPLE_IETF_DSCP_TO_IEEE8021Q_TT(dscp)`.

## Dependencies
The file depends on DSCP constants and helpers from `net/dscp.h`, IEEE 802.1Q traffic type definitions from `net/ieee8021q.h`, compile-time array sizing, and printk logging.

## Integration Points
Drivers or qdisc/configuration code can use these helpers to translate packet or policy markings into hardware traffic classes based on the number of available queues. DSCP mapping provides a bridge from IP-layer markings to link-layer traffic type decisions.

## Risks
The mapping is policy-heavy: changing a table or DSCP case can alter quality-of-service behavior. `ieee8021q_tt_to_tc()` logs errors for invalid caller input; frequent misuse could create noisy logs. The `tt < 0` check depends on the enum's signedness in C but still expresses the intended validation. Fallthrough in the DSCP switch is intentional for grouped mappings and should remain clear.

## Test/Build Signals
Compile-time table-size assertions are the strongest local build signal. Runtime tests should cover all traffic types for every queue count from one to eight, invalid traffic type values, invalid queue counts, every explicit DSCP case, and fallback DSCP values. Exported GPL symbols provide link-time validation for consumers.
