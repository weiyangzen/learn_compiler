# Research: sources/linux/drivers/net/ppp/pppox.c

## Purpose
`pppox.c` implements the generic PF_PPPOX socket-family dispatcher used by PPP-over-X protocols. It does not carry protocol data itself; instead it registers the address family, keeps a small protocol table indexed by `PX_*` protocol numbers, and forwards socket creation and protocol-specific ioctls to registered protocol modules such as PPPoE and PPTP.

## Important APIs/Data Structures
- `pppox_protos[PX_MAX_PROTO + 1]` stores registered `struct pppox_proto` handlers.
- `register_pppox_proto()` and `unregister_pppox_proto()` are exported registration APIs for protocol modules.
- `pppox_unbind_sock()` is exported and unregisters an attached PPP channel when a socket is bound or connected.
- `pppox_ioctl()` implements common PPPoX ioctl handling, especially `PPPIOCGCHAN`, then delegates unknown commands to the selected protocol handler.
- `pppox_create()` is the PF_PPPOX `net_proto_family.create` entry point.

## Control Flow
Module initialization calls `sock_register()` for `PF_PPPOX`. A userspace socket creation reaches `pppox_create()`, which validates the requested protocol number, autoloads `net-pf-%d-proto-%d` if the protocol slot is empty, takes the owning module reference, invokes the protocol's `create()` callback, and releases the module reference. Common ioctls lock the socket, inspect `sk_state`, and either return the PPP channel index or delegate to `pppox_protos[sk->sk_protocol]->ioctl`.

## Dependencies
This file depends on the kernel socket layer, PPP channel infrastructure, PPP ioctls, module autoloading, and the PPPoX UAPI definitions in `linux/if_pppox.h`. Protocol modules depend on its exported symbols to plug into `PF_PPPOX`.

## Integration Points
PPP protocol drivers register `struct pppox_proto` entries for protocol numbers such as `PX_PROTO_OE` and `PX_PROTO_PPTP`. `pppox_unbind_sock()` integrates with `ppp_unregister_channel()` and is called by protocol release, disconnect, and device teardown paths.

## Risks
The protocol table is a global unsynchronized array; correctness assumes registration/unregistration are not racing in unsafe ways with active create paths beyond module reference protection. `pppox_ioctl()` indexes by `sk_protocol`, so protocol implementations must set valid values. State-bit transitions around `PPPOX_BOUND`, `PPPOX_CONNECTED`, and `PPPOX_DEAD` must stay consistent with PPP channel lifetime.

## Test/Build Signals
Build coverage comes from enabling PPPoX protocol users such as PPPoE or PPTP. Runtime signals include successful `socket(PF_PPPOX, ...)`, module autoload for protocol numbers, `PPPIOCGCHAN` returning a valid channel only after connection, and protocol-specific ioctl fallback returning `-ENOTTY` when unsupported.
