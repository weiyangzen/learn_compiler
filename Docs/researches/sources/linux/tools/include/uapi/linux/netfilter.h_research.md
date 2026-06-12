# Research: sources/linux/tools/include/uapi/linux/netfilter.h

## Purpose

`netfilter.h` defines common netfilter verdict values, verdict encoding helpers, hook numbers for IPv4/IPv6-style inet processing, device hooks, and protocol family identifiers.

## Important APIs and Data Structures

Important macros include `NF_DROP`, `NF_ACCEPT`, `NF_STOLEN`, `NF_QUEUE`, `NF_REPEAT`, deprecated `NF_STOP`, `NF_VERDICT_MASK`, `NF_VERDICT_FLAG_QUEUE_BYPASS`, `NF_QUEUE_NR(x)`, and `NF_DROP_ERR(x)`. `enum nf_inet_hooks` defines prerouting, local-in, forward, local-out, postrouting, and hook count. `enum nf_dev_hooks` defines ingress, egress, and hook count.

## Control Flow

Netfilter users encode a verdict in low bits and optional queue or error data in higher bits. Hook users register or interpret verdicts at specific packet traversal points.

## Dependencies

The header includes `<linux/types.h>`, `<linux/compiler.h>`, `<linux/in.h>`, and `<linux/in6.h>`, tying netfilter constants to IPv4 and IPv6 UAPI families.

## Integration Points

It is the common base for iptables/nftables-related UAPI headers and is included by `netfilter_arp.h` for ARP hook constants.

## Risks

Verdict values are encoded bitfields, not just small enums. Queue numbers and drop errno values occupy upper bits and must be masked correctly. `NF_STOP` is deprecated but remains for userspace compatibility.

## Test and Build Signals

Signals include netfilter users compiling, verdict encode/decode tests, queue number delivery checks, drop errno propagation, and hook ordering tests for inet and device paths.
