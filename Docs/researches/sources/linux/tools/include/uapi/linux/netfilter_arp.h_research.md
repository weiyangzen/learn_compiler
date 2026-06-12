# Research: sources/linux/tools/include/uapi/linux/netfilter_arp.h

## Purpose

`netfilter_arp.h` defines ARP-specific netfilter hook constants. It is a small compatibility header layered on the common netfilter verdict and hook infrastructure.

## Important APIs and Data Structures

There are no structs. The header defines `NF_ARP` as the ARP protocol family identifier for this context, hook constants `NF_ARP_IN`, `NF_ARP_OUT`, `NF_ARP_FORWARD`, and `NF_ARP_NUMHOOKS`.

## Control Flow

ARP netfilter users select one of the three hook points for inbound, outbound, or forwarded ARP packets and use common netfilter verdict values from the included base header.

## Dependencies

The file includes `<linux/netfilter.h>`, inheriting verdict constants and common netfilter definitions.

## Integration Points

It integrates ARP filtering userspace and kernel hook registration with the broader netfilter UAPI.

## Risks

The header is intentionally narrow. Consumers must not confuse these ARP hook numbers with inet hook numbers from `netfilter.h`, even though verdict values are shared.

## Test and Build Signals

Signals include ARP netfilter code compiling, hook registration or rule installation using the three hook constants, and packet tests showing inbound, outbound, and forwarded ARP verdict handling.
