# Research: sources/linux/include/uapi/linux/mpls_iptunnel.h

## Purpose
This header defines MPLS IP tunnel netlink attributes for pushing label stacks through route encapsulation. The leading source comment describes: mpls tunnel api Authors: Roopa Prabhu <roopa@cumulusnetworks.com> This program is free software; you can redistribute it and/or modify it under the terms of the GNU General Public License as published by the Free Software Foundation; either.

## Important APIs/Data Structures
Anonymous enum constants include `MPLS_IPTUNNEL_UNSPEC`, `MPLS_IPTUNNEL_DST`, `MPLS_IPTUNNEL_TTL`. The header exports 1 object-like macros and 0 function-like helper macros; dominant macro families are `MPLS_IPTUNNEL` (1). Representative macros: `MPLS_IPTUNNEL_MAX` = `(__MPLS_IPTUNNEL_MAX - 1)`.

## Control Flow
There is no local executable control flow. Runtime behavior is driven by user space selecting commands, attributes, flags, states, or verdicts from this header and serializing them into socket options, rtnetlink, generic-netlink, or netfilter messages handled elsewhere.

## Dependencies
It has no explicit include dependencies beyond its include guard. Its semantic dependencies are the kernel subsystem and user-space tooling that agree on the exact numeric constants, struct sizes, and reserved-field rules declared here.

## Integration Points
Integration points include rtnetlink, generic netlink, socket options, networking tools, and kernel protocol modules that serialize these attributes across the user/kernel ABI. For compiler or binding research, this file should be treated as a user/kernel ABI contract: names are documentation, but numeric values, field order, alignment, and ioctl/netlink encodings are the compatibility surface.

## Risks
Netlink enum numbering is append-only in practice; changing attribute IDs, policy expectations, or multicast group names can break iproute2 and other tools. Reserved fields and flags should remain zeroed or feature-gated as documented by the owning subsystem, and translators should preserve aliases rather than deduplicating them blindly.

## Test/Build Signals
Header-level build signals are successful preprocessing and compilation of C files that include this UAPI header with `__u*`/`__s*` types resolved by its includes. Practical signals include networking selftests or tool builds that exercise these constants through netlink/socket APIs, plus kernel builds of the matching protocol module. This work item's report artifact is `Docs/researches/sources/linux/include/uapi/linux/mpls_iptunnel.h_research.md`; no checklist state is modified.
