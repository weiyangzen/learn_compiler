# Research: sources/linux/tools/testing/selftests/net/netfilter/xt_string.sh

## Purpose
This shell selftest validates the iptables `string` match extension over packet offsets and fragmented payload boundaries. It compares Boyer-Moore (`bm`) and Knuth-Morris-Pratt (`kmp`) algorithms across `--from` and `--to` ranges.

## Important APIs/Data Structures
The test creates one namespace with dummy interface `d0`, pattern `foo bar baz`, and four OUTPUT rules: `bm` and `kmp` over ranges `1000-1500` and `1400-1600`. Helpers `add_rule()`, `showrules()`, `zerorules()`, `countrule()`, and `send()` manage rules and generated UDP payloads.

## Control Flow
After dependency checks, it installs rules, then repeatedly zeros counters, sends a UDP datagram with the pattern at a chosen logical offset, and checks how many rules matched by parsing `iptables -v -S OUTPUT`. Cases cover data before `--from`, low offsets, exact end of packet, a pattern spanning fragments, start of second fragment, end of largest `--to`, and offsets beyond the range.

## Dependencies
It sources `lib.sh` and requires `socat`, `iptables`, `ip`, dummy devices, namespace support, UDP output routing, and the xt_string match extension.

## Integration Points
This is a legacy xtables regression test within the netfilter selftest suite. It uses namespace-local iptables rules to avoid touching host firewall state.

## Risks
Assertions depend on exact counter formatting in `iptables -v -S`. Fragment behavior depends on MTU and payload construction; the script assumes IPv4 plus UDP header length of 28 bytes.

## Test/Build Signals
Each failed case decrements `rc` and prints current rules. Success prints `PASS: string match tests`; exit status is `0` only if all offset expectations hold.
