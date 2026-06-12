# Research: sources/linux/tools/testing/selftests/bpf/generate_udp_fragments.py

## Purpose
Generates the C header containing prebuilt fragmented UDP IPv4 and IPv6 packets for defragmentation tests.

## Important APIs/data structures
Defines constants for veth addresses, client/server UDP ports, and the magic payload. Functions `print_header`, `print_frags`, `print_trailer`, and `main` write `ip_check_defrag_frags.h`.

## Control flow
`main()` builds a UDP/IPv4 packet with checksum disabled and a UDP/IPv6 packet with a fixed fragment id, fragments them with Scapy, emits byte arrays for each fragment, and writes the generated header next to the script.

## Dependencies
Requires Python 3, Scapy, and filesystem write access to the selftests BPF directory.

## Integration points
The generated `ip_check_defrag_frags.h` is included by IP defragmentation tests and must stay synchronized with constants in `ip_check_defrag.c`.

## Risks
Regeneration changes binary fixtures and requires Scapy availability. Constants must match the consuming test topology; otherwise packets may be valid but semantically wrong for the test.

## Test/build signals
Successful execution rewrites `ip_check_defrag_frags.h` with IPv4 `frag_*` and IPv6 `frag6_*` arrays.
