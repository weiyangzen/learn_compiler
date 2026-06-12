# Research: sources/linux/net/mpls/Makefile

## Purpose
The MPLS `Makefile` maps MPLS Kconfig symbols to kernel objects.

## Important APIs/Data Structures
- `obj-$(CONFIG_NET_MPLS_GSO) += mpls_gso.o` builds GSO helper support.
- `obj-$(CONFIG_MPLS_ROUTING) += mpls_router.o` builds the aggregate routing object.
- `obj-$(CONFIG_MPLS_IPTUNNEL) += mpls_iptunnel.o` builds IP-over-MPLS tunnel support.
- `mpls_router-y := af_mpls.o` defines the current routing aggregate contents.

## Control Flow
- There is no runtime control flow; build inclusion follows Kconfig values.
- When MPLS routing is enabled, `af_mpls.o` is linked into `mpls_router.o`.

## Dependencies
- Depends on symbols declared in `sources/linux/net/mpls/Kconfig`.
- Requires the referenced MPLS source files to compile when selected.

## Integration Points
- Produces MPLS objects for the kernel networking build.
- The aggregate `mpls_router.o` can grow by adding more `mpls_router-y` members.

## Risks
- Adding routing sources without updating `mpls_router-y` leaves code unbuilt.
- Configuration-dependent builds may miss errors in objects not selected by the current config.

## Test/Build Signals
- Successful selected builds validate object names and source availability.
- No test targets are defined in this file.
