# Research: sources/linux/include/linux/seg6_iptunnel.h

## Purpose
This header wraps uapi definitions for SRv6 IP tunnel encapsulation.

## Important APIs/Data Structures
It defines no local kernel helpers. It includes `uapi/linux/seg6_iptunnel.h`, which provides ABI data used to configure Segment Routing tunnel behavior.

## Control Flow
There is no direct control flow. Tunnel setup and packet processing code include this wrapper to access shared encapsulation-mode and attribute definitions.

## Dependencies
The only direct dependency is `uapi/linux/seg6_iptunnel.h`.

## Integration Points
It integrates SRv6 tunnel code with netlink/user-space configuration APIs for applying SRH encapsulation to routes or tunnel actions.

## Risks
The wrapper itself performs no validation. Consumers must handle attribute validation, route semantics, and packet encapsulation constraints.

## Test/Build Signals
Build signals are successful compilation of SRv6 tunnel users. Runtime signals include correct route configuration, packet encapsulation, and interoperability with iproute2-style tooling.
