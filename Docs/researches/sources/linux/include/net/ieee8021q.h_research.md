# Research: sources/linux/include/net/ieee8021q.h

## Purpose
Defines IEEE 802.1Q traffic type values and optional helpers for mapping IETF DSCP values to traffic types and traffic classes.

## Important APIs/Data Structures
`enum ieee8021q_traffic_type` names the eight priority traffic types from background through network control. `SIMPLE_IETF_DSCP_TO_IEEE8021Q_TT()` provides a direct high-three-bit DSCP mapping. Optional APIs are `ietf_dscp_to_ieee8021q_tt()` and `ieee8021q_tt_to_tc()`, with `-EOPNOTSUPP` stubs when helper support is disabled.

## Control Flow
Callers map DSCP to a traffic type, then map that type to a hardware/software traffic class given queue count. The header itself only dispatches to real helpers or config-disabled stubs.

## Dependencies
Depends on errno definitions and `CONFIG_NET_IEEE8021Q_HELPERS`.

## Integration Points
Used by QoS, traffic-class selection, priority mapping, and drivers or qdiscs that need 802.1Q traffic-type semantics.

## Risks
The simple macro is not necessarily the same as the full helper policy. Disabled helper configs return `-EOPNOTSUPP`, so callers must not treat negative values as traffic classes.

## Test/Build Signals
Signals include builds with helper config enabled/disabled, DSCP-to-traffic-type mapping tests, queue-count mapping behavior, and error handling for unsupported helpers.
