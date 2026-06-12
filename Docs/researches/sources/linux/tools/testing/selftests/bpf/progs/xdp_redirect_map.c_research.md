# Research: sources/linux/tools/testing/selftests/bpf/progs/xdp_redirect_map.c

## Purpose
This file provides XDP programs for redirect-map selftests, packet counting, and source MAC capture. It exercises devmap redirects and simple map-backed observations.

## Important APIs/Data Structures
It defines `tx_port` as a `BPF_MAP_TYPE_DEVMAP`, `rxcnt` as an array of packet counters, and `rx_mac` as an array storing source MAC values. It uses `bpf_redirect_map`, `bpf_map_lookup_elem`, `bpf_map_update_elem`, and `bpf_printk`.

## Control Flow
Three redirect programs send packets to devmap keys 0, 1, and 2. Three count programs share `xdp_count`, which validates the Ethernet header, counts IPv4 packets in the selected counter slot, and passes the packet. Two store programs share `store_mac`, which stores the source MAC of IPv4 packets into `rx_mac`.

## Dependencies
It depends on Ethernet headers, BPF endian helpers, XDP action constants, and map helper support.

## Integration Points
Userspace tests populate the devmap with egress ifindexes, attach the redirect programs, and inspect `rxcnt` or `rx_mac` maps to verify packet delivery and source identity.

## Risks
Counting and MAC storage intentionally ignore non-IPv4 traffic. The source-MAC debug `bpf_printk` is noisy if used under high packet rates.

## Test/Build Signals
Expected signals are successful load of all XDP entry points, redirect helper return codes for populated devmap entries, counter increments for IPv4, and stored MAC values for matching packets.
