# Research: sources/linux/include/uapi/linux/atmdev.h

## Purpose
`atmdev.h` defines ATM device-driver UAPI constants, statistics structures, interface ioctls, backend identifiers, loopback modes, buffer wrappers, CI ranges, QoS modification flags, and VC state labels.

## Important APIs/Data Structures
Key structures are `atm_aal_stats`, `atm_dev_stats`, `atm_iobuf`, and `atm_cirange`. Ioctls cover link rate, names, type, ESI, addresses, CI range, LECS addresses, stats, loopback, single-copy mode, backend selection, new backend interfaces, and point-to-multipoint party operations. Backend IDs include raw, PPP, and BR2684. Loopback macros encode local and remote AAL/ATM/PHY/analog modes.

## Control Flow
Userspace management tools query device information, configure local ATM addresses, inspect or reset statistics, set loopback modes, select protocol backends, and manage p2mp parties through `atmif_sioc` or `atm_iobuf` wrappers.

## Dependencies
The header includes `linux/atmapi.h`, `linux/atm.h`, and `linux/atmioc.h`.

## Integration Points
It is the central driver-management ABI for ATM hardware and is used by ATM core tools, backend modules, CLIP, PPPoATM, BR2684, LANE, and driver-private headers.

## Risks
Many ioctls use `_IOW` even for get-style operations as historical ABI. Loopback and backend changes can disrupt active VCs. `void __user *` buffers require careful length validation.

## Test/Build Signals
Signals include UAPI layout tests, management ioctl tests for names/stats/address/loopback/backend, unsupported-device negative tests, and 32-bit compatibility checks for `atm_iobuf`.
