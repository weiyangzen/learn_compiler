# Research: sources/linux/tools/testing/selftests/net/netfilter/conntrack_resize.sh

## Purpose
`conntrack_resize.sh` is a conntrack table stress and consistency test. It checks sysctl bounds, dump consistency, table resizing under load, flushing, timeout changes, and disabled conntrack behavior.

## Important APIs/Data Structures
The script tracks original `nf_conntrack_max` and `nf_conntrack_buckets`, uses temporary files for sorted dumps, and creates namespaces `nsclient1` and `nsclient2`. Important functions include `insert_ctnetlink`, `ctresize`, `ctflush`, `ct_pingflood`, `ct_udpflood`, `ct_udpclash`, `ct_nulldump_loop`, `check_dump`, and `check_sysctl_immutable`.

## Control Flow
It loads conntrack, checks sysctl availability and aliases, validates namespace sysctl immutability or per-net limits, enables conntrack via nftables, then runs: max-limit enforcement, dump count/duplicate checks, resize-plus-flood stress, and disabled-conntrack checks. Cleanup restores init namespace sysctls.

## Dependencies
It requires `conntrack`, `nft`, `sysctl`, `modprobe`, root privileges, veth namespaces, optional `socat`, and optional `udpclash`.

## Integration Points
This test integrates ctnetlink insertion via the `conntrack` CLI, procfs dumps, nftables conntrack activation, kernel taint monitoring, and global conntrack hash resizing.

## Risks
It mutates global conntrack sysctls and restores them only through cleanup. The stress workload is inherently race-oriented and can be resource intensive; `KSFT_MACHINE_SLOW=yes` reduces insertion count.

## Test/Build Signals
Pass lines report expected connection counts, dump consistency, and clean taint after resize/flood. Any count mismatch, mutable forbidden sysctl, or new kernel taint exits nonzero.
