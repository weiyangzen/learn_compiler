# Research: sources/linux/include/uapi/linux/seg6_iptunnel.h

## Purpose
`seg6_iptunnel.h` defines lightweight tunnel attributes and encapsulation modes for IPv6 Segment Routing. It is used to install route encapsulation metadata that adds or inserts SRv6 headers.

## Important APIs/Data Structures
The attribute enum includes `SEG6_IPTUNNEL_SRH` and its max value. `struct seg6_iptunnel_encap` stores the mode and a pointer-style flexible SRH payload. `SEG6_IPTUN_ENCAP_SIZE()` computes the payload size from the SRH length. The mode enum distinguishes inline, encap, L2 encap, encap with reduced SRH, and L2 encap with reduced SRH.

## Control Flow
Userspace encodes an SRH and encapsulation mode in rtnetlink route attributes. The kernel validates the SRH, stores it in lightweight tunnel state, and uses the selected mode to transform packets on route output.

## Dependencies
The header depends on `linux/seg6.h` for `struct ipv6_sr_hdr` and on rtnetlink lightweight tunnel conventions.

## Integration Points
Integration points include SRv6 route configuration, `ip route encap seg6`, IPv6 output processing, and packet capture/diagnostic tools.

## Risks
The flexible SRH payload is length-sensitive, and `SEG6_IPTUN_ENCAP_SIZE()` depends on a valid `hdrlen`. Incorrect mode handling can create packets that peers reject or that violate MTU expectations. Reduced encapsulation modes require careful segment-list validation.

## Test/Build Signals
Signals include route add/dump tests for each mode, malformed SRH rejection, packet output captures verifying inline versus encap behavior, and MTU/error-path tests.

