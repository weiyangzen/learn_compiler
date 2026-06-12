# Research: sources/linux/net/atm/signaling.c

## Purpose
`signaling.c` implements the kernel side of ATM SVC signaling daemon communication. It attaches a special meta VCC as `sigd`, queues signaling requests to userspace, receives userspace replies, and updates waiting SVC VCCs.

## Important APIs/Data Structures
The global `struct atm_vcc *sigd` identifies the signaling daemon VCC. Important functions are `sigd_attach`, `sigd_enq`, `sigd_enq2`, `sigd_send`, `modify_qos`, and `sigd_close`. Messages use `struct atmsvc_msg`, message types such as `as_connect`, `as_okay`, `as_error`, `as_indicate`, `as_close`, `as_modify`, `as_addparty`, and `as_dropparty`.

## Control Flow
`sigd_attach` binds a VCC to a synthetic ATM device and marks it meta/ready. Kernel SVC operations call `sigd_enq*`, which allocates an `atmsvc_msg`, embeds VCC references, copies addresses/QoS, queues the skb on `sigd` receive queue, and marks the VCC registered. Userspace replies by sending on the daemon VCC; `sigd_send` validates embedded VCC pointers against `vcc_hash`, then clears wait flags, updates socket errors, sets assigned PVC information, queues incoming call indications, or releases VCCs. Closing `sigd` purges pending requests and asynchronously releases registered SVC VCCs.

## Dependencies
The file depends on ATM SVC message UAPI, skbuff queues, wait/scheduling primitives, `resources.h`, `signaling.h`, and VCC globals from the ATM core.

## Integration Points
`ioctl.c` attaches the daemon via `ATMSIGD_CTRL`. `svc.c` blocks on `ATM_VF_WAITING` while signaling messages are in flight. `common.c` provides `vcc_release_async` and VCC hash locking. Proc code observes the `sigd` global indirectly.

## Risks
The userspace protocol carries kernel VCC pointers as opaque tokens, so pointer validation in `find_get_vcc` and strict attach privileges are critical. Waiters depend on `ATM_VF_WAITING` clearing and `sk_state_change` wakeups. Queueing allocates with retry loops that call `schedule`, so dead daemon behavior can stall SVC operations.

## Test/Build Signals
Runtime signals include privileged signaling daemon attach, bind/connect/listen/accept request delivery, correct `as_okay/as_error/as_close` handling, incoming call queue behavior under accept backlog pressure, QoS modify replies, daemon close releasing waiters with `EUNATCH`, and no invalid VCC pointer acceptance.
