# Research: sources/linux/drivers/net/ovpn/netlink-gen.h

## Purpose
This generated header declares the OpenVPN generic netlink policies, family object, multicast group indexes, and callback prototypes used by generated dispatch code and handwritten netlink handlers.

## Important APIs/Data Structures
It declares extern policy arrays for key configuration, key direction, peer attributes, and command-specific nested inputs. It declares `ovpn_nl_pre_doit`, `ovpn_nl_post_doit`, peer command handlers, key command handlers, enum `OVPN_NLGRP_PEERS`, and extern `struct genl_family ovpn_nl_family`.

## Control Flow
The header has no runtime flow. It defines the interface used by generic netlink registration and command dispatch: generated ops call the declared handlers, and registration code passes `ovpn_nl_family` to generic netlink.

## Dependencies
It includes netlink, generic netlink, and UAPI OpenVPN definitions. The generated source and handwritten netlink implementation must both agree with this header.

## Integration Points
`netlink-gen.c` defines the objects declared here. Handwritten netlink code implements the callbacks. Notification code uses the multicast group enum and family pointer.

## Risks
As generated code, manual edits can be lost or desynchronize the YAML specification, UAPI, and implementation. Prototype mismatches break builds, while policy bound mismatches can create userspace ABI regressions.

## Test/Build Signals
Build with `CONFIG_OVPN` to ensure all declared callbacks are implemented and all extern arrays are defined. Regeneration from the YAML spec should produce no unexpected semantic differences.
