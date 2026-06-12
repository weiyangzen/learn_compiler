# Research: sources/linux/include/uapi/linux/atmmpc.h

## Purpose
`atmmpc.h` defines the Multi-Protocol Over ATM client/server daemon control ABI for MPOA shortcut setup, cache management, and parameter exchange.

## Important APIs/Data Structures
Ioctls include `ATMMPC_CTRL` and `ATMMPC_DATA`. `struct atmmpc_ioc` identifies MPOA socket role. Control records include ingress and egress cache info, `struct mpc_parameters`, `struct k_message`, and `struct llc_snap_hdr`. Constants identify MPOA device TLVs, device roles, default MPC parameters, kernel-to-daemon messages, daemon-to-kernel messages, and reload events.

## Control Flow
The MPOA daemon registers control/data sockets, receives kernel messages to resolve or purge shortcuts, sends replies and parameter updates, and handles cache lifecycle events for ingress and egress paths.

## Dependencies
The header includes `linux/atmapi.h`, `linux/atmioc.h`, `linux/atm.h`, and `linux/types.h`.

## Integration Points
It integrates ATM MPOA userspace daemons, kernel cache management, and LANE/ATM addressing.

## Risks
The protocol is stateful and message-number driven; mismatched daemon/kernel versions can desynchronize caches. Wrong shortcut or purge handling can route traffic incorrectly.

## Test/Build Signals
Signals include daemon build coverage, control/data registration tests, message round-trip tests for resolution/purge/keepalive paths, and cache timeout/reload scenarios.
