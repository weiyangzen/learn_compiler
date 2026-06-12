# Research: sources/linux/include/linux/seg6_local.h

## Purpose
This header wraps the uapi definitions for local SRv6 endpoint behaviors.

## Important APIs/Data Structures
It adds no kernel-local structures or functions. It includes `uapi/linux/seg6_local.h`, which defines ABI constants and attributes for local Segment Routing actions.

## Control Flow
There is no executable logic here. Local SRv6 endpoint implementation code includes it to interpret behavior IDs and netlink attributes.

## Dependencies
The only direct dependency is `uapi/linux/seg6_local.h`.

## Integration Points
It connects SRv6 local endpoint code with user-space configuration of End, End.X, End.DX*, End.DT*, and related behavior attributes as defined by the uapi header.

## Risks
The wrapper does not encode behavior semantics or validation. Consumers must validate attributes and enforce per-action requirements.

## Test/Build Signals
Build signals are include compatibility with SRv6 local behavior code. Runtime signals come from route/action configuration tests and packet behavior validation in networking consumers.
