# Research: sources/linux/net/batman-adv/bat_algo.c

## Purpose
`bat_algo.c` manages BATMAN-adv routing algorithm registration, selection, module parameter validation, and netlink dumping of supported algorithms.

## Important APIs/Data Structures
The global default algorithm string is `batadv_routing_algo`, initialized to `BATMAN_IV`. Registered algorithms are stored in `batadv_algo_list` as `struct batadv_algo_ops` entries. Public functions include `batadv_algo_init`, `batadv_algo_get`, `batadv_algo_register`, `batadv_algo_select`, and `batadv_algo_dump`.

## Control Flow
Module initialization initializes the hlist. Individual algorithms call `batadv_algo_register`, which rejects duplicate names and ensures required interface and neighbor callbacks exist before adding to the list. Mesh-interface creation calls `batadv_algo_select` to assign `bat_priv->algo_ops`. The `routing_algo` module parameter validates requested names against the registered list before accepting them. Netlink dump iterates the list using `cb->args[0]` as skip state and emits `BATADV_ATTR_ALGO_NAME`.

## Dependencies
The file depends on `main.h` for `struct batadv_algo_ops`, netlink/genetlink APIs, module parameter APIs, UAPI `batman_adv.h`, and `netlink.h` for the BATMAN-adv generic netlink family.

## Integration Points
`bat_iv_ogm.c` and `bat_v.c` register their `batadv_algo_ops` here. Mesh setup code selects an algorithm by name. Userspace can set `routing_algo` and query supported algorithms over generic netlink.

## Risks
Registration requires only a subset of callbacks, while other code may assume optional callbacks exist for selected features. The module parameter can only accept algorithms registered before parameter setting is evaluated. The algorithm list is not protected by runtime locks, so it assumes registration is init-time/static.

## Test/Build Signals
Good build signals are successful registration of BATMAN IV and, when enabled, BATMAN V. Runtime signals include invalid `routing_algo` rejection, valid algorithm selection during mesh creation, and netlink `GET_ROUTING_ALGOS` returning all registered names with multipart dump continuation working.
