# Research: sources/linux/net/xfrm/xfrm_output.c

## Purpose
`xfrm_output.c` implements common outbound XFRM/IPsec processing. It prepares transport, tunnel, BEET, route-optimization, and custom mode headers; invokes transform output; handles stacked destinations, netfilter postrouting, GSO, hardware offload setup, and PMTU errors.

## Important APIs/data structures
- `xfrm_output()` is the top-level outbound entry point.
- `xfrm_output_resume()` resumes stacked output after transforms or async completion.
- `xfrm4_tunnel_check_size()` and `xfrm6_tunnel_check_size()` enforce PMTU and emit local or ICMP errors.
- `xfrm_local_error()` reports local PMTU errors through AF callbacks.
- `pktgen_xfrm_outer_mode_output()` exposes mode preparation for pktgen when enabled.
- Helpers prepare IPv4/IPv6 transport, tunnel, BEET, and route-optimization headers.

## Control flow
`xfrm_output()` clears protocol control blocks, handles packet offload direct output or normal offload eligibility, sets secpath/offload metadata, segments GSO when necessary, resolves partial checksums, and enters `xfrm_output_resume()`. Each `xfrm_output_one()` ensures head/tailroom, applies marks, prepares outer mode headers, validates state lifetime and replay overflow, updates counters, invokes transform output or offload encapsulation, pops to the child dst, and repeats until no more transform or a tunnel boundary is reached. Post-routing hooks and local output are run between stacked transforms.

## Dependencies
The file depends on destination stacking, XFRM states and mode callbacks, transform type callbacks, netfilter, GSO/checksum helpers, IPv4/IPv6 routing and ICMP, offload helpers from `xfrm_device.c`, and shared metadata helpers from `xfrm_inout.h`.

## Integration points
Protocol-specific output paths call `xfrm_output()`. Transform implementations resume via `xfrm_output_resume()`. Device offload code calls tunnel size checks and uses inner protocol metadata set here. AF-specific state callbacks provide local error reporting.

## Risks
Header pointer movement is mode-specific and easy to corrupt. Replay overflow and lifetime checks must occur under the state lock. Offload paths have separate direct-output behavior for packet tunnel mode. PMTU behavior differs for IPv4 DF, IPv6 minimum MTU, local sockets, and GSO packets.

## Test/build signals
Runtime signals include successful outbound ESP/AH/IPComp transforms, stacked SA output, async transform resume, GSO segmentation and ESP GSO marking, packet and crypto offload paths, IPv4 and IPv6 PMTU errors, BEET rejection of inner IPv4 fragments, and correct netfilter postrouting traversal.
