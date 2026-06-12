# Research: sources/linux/net/mpls/Kconfig

## Purpose
`Kconfig` defines Linux MPLS feature configuration: top-level MPLS enablement plus optional GSO, routing, and IP tunnel support.

## Important APIs/Data Structures
- `menuconfig MPLS` enables the MPLS menu and defaults off.
- `config NET_MPLS_GSO` builds helper support for MPLS GSO packet segmentation.
- `config MPLS_ROUTING` enables MPLS forwarding/routing support and depends on `PROC_SYSCTL` plus compatible IP tunnel configuration.
- `config MPLS_IPTUNNEL` enables IP-over-MPLS lightweight tunnel support and depends on `LWTUNNEL` and `MPLS_ROUTING`.

## Control Flow
- The `if MPLS` block gates all subordinate MPLS features.
- Selected symbols control object inclusion in the MPLS Makefile.

## Dependencies
- Depends on core networking indirectly through the kernel networking tree.
- Routing support depends on sysctl proc support and IP tunnel compatibility.
- IP tunnel support depends on lightweight tunnel infrastructure and MPLS routing.

## Integration Points
- Consumed by `sources/linux/net/mpls/Makefile`.
- Enables compilation of MPLS GSO, router, and tunnel objects elsewhere in the MPLS directory.

## Risks
- `MPLS_ROUTING` has a compound dependency allowing `NET_IP_TUNNEL` enabled or unavailable; configuration combinations should be checked carefully.
- User help text warns that MPLS is specialized and defaults to off.

## Test/Build Signals
- Build matrix signal is whether `CONFIG_NET_MPLS_GSO`, `CONFIG_MPLS_ROUTING`, and `CONFIG_MPLS_IPTUNNEL` select their corresponding objects.
- No tests are declared in this Kconfig file.
