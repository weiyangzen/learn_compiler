# Research: sources/linux/tools/testing/selftests/net/ovpn/json/peer0-symm-float.json

## Purpose
This fixture is the expected YNL notification stream for `peer0-symm-float` after `test.sh` runs peer lifecycle, optional float, deletion, and timeout stages.

## Important APIs/Data Structures
It is newline-delimited JSON with 9 event object(s). Event names are peer-del-ntf, peer-float-ntf. Peer IDs covered: 1, 2, 3, 1, 2, 3, 4, 5, 6. Deletion reasons: expired, userspace.

## Control Flow
`common.sh` starts a YNL subscriber, records notifications to a temp file, then `ovpn_compare_ntfs` runs `jq -s` over this fixture and the captured file. The comparison removes `ifindex`, filters IPv6 remote events, sorts by peer ID, and diffs the normalized streams.

## Dependencies
The fixture depends on the notification schema emitted by the ovpn generic netlink family and on the peer IDs chosen by `udp_peers.txt` or `tcp_peers.txt` plus the symmetric-ID and float environment flags.

## Integration Points
Its filename is selected by `ovpn_compare_ntfs`: `-symm` is used when `OVPN_SYMMETRIC_ID=1` and `-float` when `OVPN_FLOAT=1`.

## Risks
Notification ordering is normalized, but event content is exact. Any kernel schema rename, changed deletion reason, peer ID offset change, or float address change will fail the diff. This variant also expects float remote IPv4 updates before deletions.

## Test/Build Signals
The pass signal is `Checking notifications for peer ... OK` from `ovpn_compare_ntfs`; failures print a unified diff of normalized expected and received JSON.
