# Research: sources/linux/include/linux/netfilter/nf_conntrack_sctp.h

## Purpose
Defines the SCTP-specific conntrack state stored in a tracked connection.

## Important APIs/Data Structures
`ip_ct_sctp` stores the `enum sctp_conntrack` state, verification tags per conntrack direction, INIT tracking bytes per direction, last packet direction, and protocol flags.

## Control Flow
The SCTP conntrack implementation updates this structure as it sees INIT, cookie, shutdown, and data/control chunks. The header provides the storage layout and imports UAPI state values.

## Dependencies
Includes `uapi/linux/netfilter/nf_conntrack_sctp.h` for `enum sctp_conntrack` and uses `IP_CT_DIR_MAX` for directional arrays.

## Integration Points
Embedded in conntrack protocol union storage and consumed by SCTP packet validation and timeout logic.

## Risks
Verification tags are direction-sensitive and stored as big-endian values. Confusing directions or missing INIT transitions can break association tracking or allow invalid packets to refresh state.

## Test/Build Signals
Builds with SCTP conntrack support. Tests should exercise normal association setup, simultaneous/open edge cases, verification tag validation, shutdown paths, and packet direction changes.
