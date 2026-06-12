# Research: sources/linux/net/batman-adv/originator.h

## Purpose
`originator.h` declares the originator and neighbor management API used by routing, forwarding, netlink, multicast forwarding, and mesh lifecycle code. It also provides inline hash selection and kref put wrappers for originator-related objects.

## Important APIs and Data Structures
- Declares originator hash comparison, initialization/free, purge, creation, lookup, and netlink dump functions.
- Declares hard-interface neighbor, per-originator neighbor, neighbor-ifinfo, originator-ifinfo, and originator-VLAN get/new/release functions.
- `batadv_choose_orig()` hashes an Ethernet address with `jhash()` and maps it to a hash bucket.
- Inline put helpers wrap kref release for `batadv_orig_node_vlan`, `batadv_neigh_ifinfo`, `batadv_hardif_neigh_node`, `batadv_neigh_node`, `batadv_orig_ifinfo`, and `batadv_orig_node`.

## Control Flow
- Runtime control flow in this header is limited to `batadv_choose_orig()` and NULL-tolerant put wrappers.
- The API establishes ownership transfer: get/new/find functions return referenced objects, and callers release them through the corresponding inline put helper.

## Dependencies
- Includes `main.h`, compiler annotations, Ethernet constants, jhash, kref, netlink, skb, and type headers.
- Depends on structure definitions from local `types.h` through `main.h`.

## Integration Points
- `main.c` uses originator init/free in mesh lifecycle.
- `multicast_forw.c` uses routing lookup through `batadv_orig_to_router()`.
- `netlink.c` routes originator and hardif-neighbor dump commands to declarations from this header.
- Routing algorithms use originator, neighbor, and interface-specific state accessors.
- TT, gateway, DAT, and fragmentation subsystems interact with originator lifetime through the implementation.

## Risks
- The NULL-tolerant put helpers make cleanup paths concise but can hide missing references in callers.
- `batadv_choose_orig()` assumes the data pointer addresses exactly `ETH_ALEN` bytes of originator MAC data.
- New users must respect RCU/kref ownership rules; holding raw pointers from lists without acquiring krefs can race originator purging.
- The sentinel `BATADV_IF_DEFAULT` is used in APIs typed as hard-interface pointers, so callers must understand it can be NULL by design.

## Test and Build Signals
- Build checks should catch signature mismatches across routing and netlink users.
- Unit-style validation should cover hash bucket stability, get/new/put reference pairing, NULL put safety, and dump callbacks using the declared APIs under valid and invalid netlink inputs.
