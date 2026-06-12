# Research: sources/linux/include/linux/netfilter/nf_conntrack_sane.h

## Purpose
Defines the minimal private state for the SANE conntrack helper, which tracks Scanner Access Now Easy control traffic on its well-known port.

## Important APIs/Data Structures
`SANE_PORT` is 6566. `enum sane_state` distinguishes normal traffic from a start request in progress. `nf_ct_sane_master` stores the current helper state for one master connection.

## Control Flow
The helper implementation records transitions in `nf_ct_sane_master.state` as it observes SANE control messages. This header contains no executable parser, only the state model shared with conntrack storage.

## Dependencies
No external includes are needed beyond compiler/kernel basics already available to users of this header.

## Integration Points
The state structure is embedded in conntrack helper private data for SANE master connections and is interpreted by the SANE helper implementation.

## Risks
The state model is intentionally small; helper logic must validate packet content before transitioning from normal to start-requested state. Incorrect state retention could create expectations for unrelated traffic.

## Test/Build Signals
Build coverage comes from SANE conntrack helper configurations. Runtime tests should include normal sessions, start-request sequences, and incomplete or malformed control traffic.
