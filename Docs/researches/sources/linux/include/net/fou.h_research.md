# Research: sources/linux/include/net/fou.h

## Purpose
Declares Foo-over-UDP and GUE tunnel encapsulation helpers used by IP tunnel transmit paths.

## Important APIs/Data Structures
The header exposes `fou_encap_hlen()` and `gue_encap_hlen()` for encapsulation header sizing, `__fou_build_header()` and `__gue_build_header()` for skb header construction, and `register_fou_bpf()` for BPF-related FOU registration.

## Control Flow
Tunnel code computes required headroom from an `ip_tunnel_encap`, then calls the appropriate build helper to push or populate encapsulation headers and update protocol/source-port outputs. There is no inline implementation here.

## Dependencies
Includes skb definitions, generic flow keys, GUE definitions, IP tunnel definitions, and UDP helpers.

## Integration Points
Used by UDP-based tunnel modes, especially FOU and GUE encapsulation configured through IP tunnel metadata. It links tunnel transmit code with UDP header construction and optional BPF registration.

## Risks
Header length and builder behavior must agree; otherwise skb headroom or protocol offsets can be wrong. The builder outputs protocol and source port by pointer, so callers must treat them as modified values.

## Test/Build Signals
Compile signals are tunnel configurations that enable FOU/GUE. Runtime signals are successful tunnel packet transmission, correct UDP ports and inner protocol values, and BPF FOU registration success when enabled.
