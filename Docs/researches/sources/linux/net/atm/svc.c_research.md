# Research: sources/linux/net/atm/svc.c

## Purpose
`svc.c` implements the PF_ATMSVC socket family for switched virtual circuits. It provides SVC bind/connect/listen/accept, signaling daemon interactions, SVC-specific socket options, multipoint party management, and protocol-family registration.

## Important APIs/Data Structures
Key objects are `svc_proto_ops`, `svc_family_ops`, `struct atm_vcc`, `struct sockaddr_atmsvc`, `struct atm_sap`, `struct atmsvc_msg`, and VCC flags such as `ATM_VF_WAITING`, `ATM_VF_REGIS`, `ATM_VF_LISTEN`, `ATM_VF_SESSION`, and `ATM_VF_RELEASED`. Public API from this file is `svc_change_qos`, plus `atmsvc_init` and `atmsvc_exit`.

## Control Flow
`svc_create` initializes a common VCC with SVC address families. `svc_bind`, `svc_connect`, and `svc_listen` validate state/QoS/SAP, enqueue requests to `sigd`, wait for `ATM_VF_WAITING` to clear, then map daemon replies into socket state. `svc_accept` creates a child SVC socket, consumes an indicated call from the listener queue, connects the child to the supplied PVC, sends `as_accept`, and waits for daemon confirmation. `svc_release` disconnects registered calls and rejects queued indications before calling common release. SVC ioctls implement add/drop party for multipoint sessions, otherwise falling back to common VCC ioctl.

## Dependencies
The file depends on socket core APIs, ATM SVC UAPI, `resources.h`, `common.h`, `signaling.h`, and address definitions. It uses common VCC send/receive/poll/options for most socket behavior.

## Integration Points
`common.c` initializes this family through `atmsvc_init`. `signaling.c` is the async control plane. `ioctl.c` attaches the daemon required for most SVC operations. Proc views show SVC state and remote addresses.

## Risks
The blocking wait loops rely on daemon availability and signal handling. Connect interruption has complex close/error/okay races documented in the code. Accept uses listener queues and backlog accounting, so errors must remove accept queue entries and reject calls. Multipoint operations return results through `sk_err_soft`, which must be cleared atomically.

## Test/Build Signals
Runtime signals include SVC socket create in `init_net`, QoS/SAP setsockopt, bind/connect/listen with daemon replies, nonblocking connect returning `EINPROGRESS`, accept backlog behavior, add/drop party ioctls, daemon disappearance returning `EUNATCH`, and common send/receive working after successful setup.
