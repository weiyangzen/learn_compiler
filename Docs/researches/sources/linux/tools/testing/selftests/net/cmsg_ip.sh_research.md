# Research: sources/linux/tools/testing/selftests/net/cmsg_ip.sh

## Purpose
`cmsg_ip.sh` validates packet-level IP ancillary data handling from `cmsg_sender`: IPv6 dont-fragment, IPv4 TOS, IPv6 traffic class, IPv4 TTL, IPv6 hoplimit, and IPv6 extension header control messages.

## Important APIs and Data Structures
The script uses a single network namespace `NS`, dummy interface `dummy0`, IPv4 and IPv6 test addresses, and a temporary pcap file. `check_result()` tracks `TOTAL` and `BAD`. `test_dscp()` and `test_ttl_hoplimit()` are the main reusable test loops.

## Control Flow
The script verifies that `tcpdump` supports `--immediate-mode`, creates the namespace, enables unprivileged ping sockets, configures `dummy0`, and runs several matrices. The dont-fragment matrix expects `cmsg_sender` return codes to match the requested DF setting for large IPv6 sends. DSCP tests add prohibit routing rules for a selected TOS/class, capture packets with `tcpdump`, verify packet metadata, and verify rule-triggered rejection. TTL/hoplimit tests capture and grep packet metadata. The extension-header section sends basic IPv6 control-message variants and checks for success.

## Dependencies
It depends on `lib.sh`, `ip`, `tcpdump`, `grep`, `mktemp`, and the local `cmsg_sender` binary. Kernel support is needed for IP/IPv6 ancillary data, ping group ranges, raw sockets for raw-protocol cases, and dummy devices.

## Integration Points
This script is one of several consumers of `cmsg_sender.c`. It exercises cmsg-vs-setsockopt precedence using `-F/-f`, `-C/-c`, and `-L/-l`.

## Risks
Packet capture timing is race-prone despite `--immediate-mode` and short sleeps. Output matching depends on `tcpdump -v` text format. Raw socket cases may require privileges. The extension-header log message references `$ovr` even though that loop does not define it locally.

## Test and Build Signals
Success prints `OK` and exits 0. Missing `tcpdump --immediate-mode` exits with `ksft_skip`. Any mismatched return code or packet metadata increments `BAD` and exits 1.
