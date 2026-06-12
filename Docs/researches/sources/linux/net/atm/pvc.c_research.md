# Research: sources/linux/net/atm/pvc.c

## Purpose
`pvc.c` implements the PF_ATMPVC socket family for permanent virtual circuits. It maps PVC socket operations onto common VCC operations with PVC-specific sockaddr validation, bind/connect semantics, and protocol-family registration.

## Important APIs/Data Structures
The main data structures are `pvc_proto_ops`, `pvc_family_ops`, `struct sockaddr_atmpvc`, and `struct atm_vcc`. Important functions are `pvc_bind`, `pvc_connect`, `pvc_setsockopt`, `pvc_getsockopt`, `pvc_getname`, `pvc_create`, `atmpvc_init`, and `atmpvc_exit`.

## Control Flow
`pvc_create` rejects non-init network namespaces, assigns PVC proto ops, and calls `vcc_create`. `pvc_bind` validates address length/family, requires QoS, merges partial VPI/VCI state if a partial connection exists, then calls `vcc_connect`. `pvc_connect` is the same operation as bind. Socket options and data path are delegated to common VCC functions under socket lock. `atmpvc_init` registers the protocol family; exit unregisters it.

## Dependencies
The file depends on Linux socket APIs, ATM UAPI/device types, `resources.h`, and `common.h`. It also uses common helpers for poll, ioctl, timestamp, send, receive, and release behavior.

## Integration Points
ATM core initialization calls `atmpvc_init`. User PVC sockets enter `common.c` for VCC allocation, QoS validation, VPI/VCI allocation, AAL setup, send/receive, and teardown. `/proc/net/atm/pvc` observes VCCs whose socket family is `AF_ATMPVC`.

## Risks
PVC sockets require QoS before binding; accidentally relaxing this would let `vcc_connect` work with incomplete traffic parameters. Partial VPI/VCI binding is stateful via `ATM_VF_PARTIAL`, so repeated binds must preserve the intended validation behavior. The family is limited to `init_net`, so namespace changes need broader ATM audit.

## Test/Build Signals
Build signals are successful ATM core registration and `PF_ATMPVC` symbol support. Runtime signals include PVC socket creation only in init net, `SO_ATMQOS` before bind, bind/connect to concrete and partial VPI/VCI values, `getsockname` returning `sockaddr_atmpvc`, and send/receive paths using common VCC code.
